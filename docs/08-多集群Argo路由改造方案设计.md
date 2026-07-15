# 多集群 Argo 路由改造方案设计

## 1. 方案选型


| 方案                               | 思路                                                               | 评估                                                                    |
| -------------------------------- | ---------------------------------------------------------------- | --------------------------------------------------------------------- |
| **服务注册发现**                       | Argo 上线自注册，Argon Watch 刷新 client                                 | 集群数通常个位数、变更低频；引入注册中心过重；Argon 已有 WorkCluster 生命周期，再叠一层发现重复             |
| **中间件路由代理**                      | Argon → 统一 Proxy → 按 header/`workCluster` 转发各 Argo               | 多一跳延迟与故障面；Proxy 需理解全部 Argo gRPC；鉴权/流式（Watch/Logs）复杂；Argon 是唯一调用方，收益不足 |
| **ConfigMap 多地址 + 进程内 Registry** | ConfigMap 配置多集群 Argo 地址，启动全量建连；请求按 `workCluster` `Get` 对应 client | 与现网「启动读 ConfigMap → NewArgoBackend」一致；改动面可控；集群少、变更低频时足够               |


**选选型结论**：在 Argon **唯一控制面、WorkCluster 数量有限** 的前提下，**进程内 Registry + ConfigMap 多地址** 复杂度最优。

---



## 2. 总体设计



### 2.1 架构

```mermaid
flowchart LR
    CM["ConfigMap<br/>argoServers"] --> Boot["启动全量建连"]
    Boot --> Reg["ArgoBackendRegistry"]
    Job["Job / Cron / Lint"] -->|"Get(workCluster)"| Reg
    Reg --> A0["master Argo"]
    Reg --> A1["wc-01 Argo"]
    Reg --> A2["wc-02 Argo"]
    WC[(WorkCluster DB)] -.->|"kubeConfig / 状态校验"| Job
```



- **Argo URL**：仅 ConfigMap `argoServers` map  
- **集群身份 / kubeConfig**：仍用 WorkCluster DB  
- **路由键**：`workCluster` UID（与 `job.WorkCluster` 一致）



### 2.2 主调用时序

```mermaid
sequenceDiagram
    participant API as Job/Cron API
    participant Reg as ArgoBackendRegistry
    participant A as 目标集群 Argo
    participant DB as MySQL

    API->>API: 校验/默认 workCluster
    API->>Reg: Get(workCluster)
    Reg-->>API: ArgoBackend
    API->>A: CreateWorkflow / CreateCronWorkflow
    A-->>API: name, namespace
    API->>DB: BackendInfo{name, ns, workCluster}
    Note over API,DB: 后续 Suspend/Get/Log 均用 BackendInfo.WorkCluster
```



---



## 3. 配置设计



### 3.1 ConfigMap

```yaml
# 新格式
argoServers:
  master:
    url: argo-server.argo.svc:2746
    secure: false
    insecureSkipVerify: true
  tencent-tke-material:
    url: argo-server.argo.svc.wc-01.example:2746
    secure: false
```


| 规则     | 说明                                               |
| ------ | ------------------------------------------------ |
| 键      | WorkCluster **name**（可读）；运行时经 DB 映射到 UID 再 `Get` |
| 兼容     | 旧单对象 `argoServer:` → 等价 `argoServers.master`     |
| master | 必须存在；缺失则启动 Fatal                                 |
| 变更     | 改地址需重启 Argon；**不影响**已在各集群执行中的任务                  |




### 3.2 配置边界


| 配置              | 存放                                    | 用途                                |
| --------------- | ------------------------------------- | --------------------------------- |
| Argo gRPC 地址    | ConfigMap `argoServers`               | Registry 建连                       |
| kubeConfig / 状态 | WorkCluster DB                        | kube 日志/Event、Informer、校验 Running |
| 新增集群            | DB 注册 WorkCluster **且** ConfigMap 补一条 | 缺一不可                              |


---



## 4. 核心组件设计



### 4.1 ArgoBackendRegistry

核心是把「一个 `argoWfBackend`」换成「按 workCluster 取用的一组 client」；`CreateWorkflow` 等接口参数不变。

```go
type ArgoBackendRegistry interface {
    Get(workClusterUID string) (ArgoBackend, error)
    Default() ArgoBackend // master
}
```

argonJobServer 结构体改造示例：

```go
// 改造前
argoWfBackend backends.ArgoWorkflowBackend

// 改造后：内部是 map[workCluster]ArgoBackend，对外只暴露 Get
argoRegistry backends.ArgoBackendRegistry
```



### 4.2 BackendInfo

创建 Job/Cron 成功后写入；后续控制面一律 `Get(BackendInfo.WorkCluster)`。

```go
type BackendInfo struct {
    Namespace   string
    Name        string
    WorkCluster string // 新增：执行集群 UID
}
```



### 4.3 多集群 Workflow Informer

将现有 `StartControllers` 中「单 `wfClientSet` + 单 Informer」改为按 Running WorkCluster 各起一套；`Handle` / `SyncArgonJob` 复用。

```mermaid
flowchart LR
    WF0[master WF] --> I0[Informer-0]
    WF1[wc-01 WF] --> I1[Informer-1]
    I0 --> H[Handle / SyncArgonJob]
    I1 --> H
    H --> DB[(argon_jobs)]
```



```go
// StartControllers 改造示意（伪代码）
for _, wc := range runningWorkClusters {
    restCfg := restConfigFromWorkCluster(wc) // 复用 kubeConfig 解析
    wfCS := wfclientset.NewForConfigOrDie(restCfg)
    factory := wfextv.NewSharedInformerFactoryWithOptions(wfCS, 30*time.Second, ...)
    informer := factory.Argoproj().V1alpha1().Workflows()
    ctrl := NewJobController(wfCS, informer, dbManager, ...) // Handle 逻辑不变
    factory.Start(stopCh)
    go ctrl.Run(3, stopCh)
}
```



### 4.4 kube 查询

日志 / Event / Pod List：**不**新建 kube Registry；按任务 `workCluster`（或 `BackendInfo.WorkCluster`）调用已有 `GetWorkClusterK8sClient`。

```go
// 改造前：固定主集群
server.kubeClientSet.CoreV1().Pods(ns).GetLogs(pod, opts)

// 改造后：按执行集群取 client
wc, _ := common.GetRunningWorkCluster(server.dbManager, job.WorkCluster)
kube, _ := common.GetWorkClusterK8sClient(server.kubeClientSet, *wc)
kube.CoreV1().Pods(ns).GetLogs(pod, opts)
```



---



## 5. 模块改造清单


| 优先级 | 模块                        | 改造要点                                                                      |
| --- | ------------------------- | ------------------------------------------------------------------------- |
| P0  | `config`                  | `ArgoServerOpts` → `argoServers` map；兼容旧键                                 |
| P0  | `backends`                | 新增 `ArgoBackendRegistry`                                                  |
| P0  | `apiserver`               | 启动建 Registry，注入三 Server                                                   |
| P0  | `job_server`              | 全生命周期 `registry.Get`；写 `BackendInfo.WorkCluster`；Finalizer 用执行集群 wfClient |
| P0  | `cronjob_server`          | 同 Job，按 `CronJob.WorkCluster` 路由                                          |
| P0  | `argo_workflow_builder`   | 去掉 Admiralty `elect` 等注解注入                                                |
| P0  | WorkCluster 注册            | 停止预设 Admiralty 注解 / 自动安装（直投路径）                                            |
| P1  | `job_server` 日志/Event/Pod | `GetWorkClusterK8sClient`                                                 |
| P1  | `controller`              | 多集群 Informer；Namespace 标签不再依赖 `multicluster-scheduler`（直投场景）              |
| P1  | `workflow_server` Lint    | 建议跟目标集群 Argo，避免版本漂移                                                       |
| P2  | 存量                        | 无 `BackendInfo.WorkCluster` 的旧任务：约定仅查 master 或提示重建                        |


业务制品：仍由 Builder 内嵌 S3/HTTP，**不依赖**各集群单独手配 Controller `artifactRepository`。

---



## 6. 落地顺序

```mermaid
flowchart LR
    A[1. 配置 + Registry] --> B[2. Job 主路径 + BackendInfo]
    B --> C[3. CronJob / Lint / 去 Admiralty]
    C --> D[4. 日志 kube + 多 Informer]
    D --> E[5. 灰度直投 + 下线 Admiralty]
```



1. ConfigMap 多地址 + Registry + 启动校验
2. Create/Get/Suspend/Retry/Delete 走路由并落库 `WorkCluster`
3. CronJob、Lint、Builder 去 elect
4. 日志/Pod/Event 按集群；Informer 按集群拉起
5. 新任务直投；在途 Admiralty 任务结束后卸组件

---



## 7. 验收要点


| 场景                        | 期望                                                |
| ------------------------- | ------------------------------------------------- |
| 提交到 master                | Workflow 在主集群；状态/日志正常                             |
| 提交到工作集群                   | Workflow 在目标集群；无 Admiralty proxy；TaskResult 同集群闭环 |
| Suspend / Retry / 日志      | 打到正确集群，无串集群                                       |
| 改 `argoServers` 后重启 Argon | 在途任务不中断；新提交走新地址                                   |
| Lint                      | 与约定执行集群行为一致                                       |


---



## 8. 结论

采用 **ConfigMap** `argoServers` **+ 启动全量建连 +** `ArgoBackendRegistry`，按 `workCluster` UID 路由；WorkCluster DB 不存 Argo URL。控制面改造集中在 Registry、BackendInfo、Informer、kube 查询与 Admiralty 注入下线，对外 API 保持稳定，可按第 6 节分阶段落地。