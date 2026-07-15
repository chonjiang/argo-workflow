# 多集群 Argo 路由实现方案评估

---

## 一、现状约束


| 点                 | 代码事实                                                                | 对改造的含义                                |
| ----------------- | ------------------------------------------------------------------- | ------------------------------------- |
| 单一连接              | `ArgoServerOpts` 仅 `url/secure/...`；ConfigMap `argoServer` 为一份 YAML | 配置模型要扩展为多地址                           |
| 接口无集群维            | `ArgoWorkflowBackend.CreateWorkflow(ctx, ns, wf)` 等均无 workCluster   | 路由键不能塞进每个方法参数（改面大）                    |
| 调用点集中             | Job/CronJob/Workflow 各持有一个 `argoWfBackend`                          | 适合抽 **Registry**，而不是改几十个方法签名          |
| 后续操作靠 BackendInfo | `getJobBackendWorkflow` 只用 `BackendInfo.{Name,Namespace}`           | **必须**持久化执行集群，否则 Suspend/日志会打错集群      |
| WorkCluster DB    | 集群身份、kubeConfig、状态等已在表中                                             | **保留该表**；Argo URL 不入库，仍由 ConfigMap 管理 |


结论：路由改造的工程核心是 **「Registry + 调用点取 Backend」**，不是「每个 gRPC 方法加 workCluster 参数」。`NewArgoBackend` 封装不变，只是从「一个单例」变成「一组缓存 client + 按 key 取用」。

---

## 二、方案评估与优化

> 与现有「启动读 ConfigMap → `NewArgoBackend`」一致，改造边界清晰；无需改 WorkCluster 表结构。

### 2.1 架构示意

```mermaid
flowchart LR
    CM["ConfigMap<br/>argoServers map"] --> Boot["启动时全量<br/>NewArgoBackend"]
    Boot --> Reg["ArgoBackendRegistry<br/>本地缓存"]

    Job["Job / Cron / Workflow"] -->|"Get(workCluster)"| Reg
    Reg --> A0["master Argo"]
    Reg --> A1["wc-01 Argo"]
    Reg --> A2["wc-02 Argo"]

    WC[(WorkCluster DB)] -.->|"仍保留：kubeConfig / 状态校验等"| Job
```



流程简述：程序启动 → 读取 ConfigMap 创建多 client → 请求按 `workCluster` 从 Registry 取用 → WorkCluster DB 表继续承担集群身份与 kube 侧能力，不存 Argo URL。

### 2.2 「业务无感知」需要修正

对外 API（CreateJob 的 `workCluster`）可不变；「无感知」仅指业务方调用方式不变，**Argon 控制面**下列四点必须改：


| 必改点                            | 现状                                        | 改造要点                                                              |
| ------------------------------ | ----------------------------------------- | ----------------------------------------------------------------- |
| `BackendInfo` 增加 `WorkCluster` | 只存 Workflow 的 `name/namespace`，默认打唯一 Argo | 创建时写入执行集群；后续 Get/Suspend/Retry 用它 `registry.Get`                  |
| Builder 去掉 Admiralty 注解注入      | 非 master 任务注入 `elect` 等，靠 Pod 代理到子集群      | 改为 Workflow 直投目标集群，不再注入 Admiralty 相关注解                            |
| 日志 / Event 的 kubeClient        | 固定主集群 `kubeClientSet` 读 Pod               | 按 `workCluster` 调已有 `GetWorkClusterK8sClient`，到执行集群读              |
| Workflow Informer              | 只 Watch 主集群 Workflow，回调 `SyncArgonJob`    | 每个 Running 工作集群各起一套 Informer（复用 Handle）；短期可用 Registry Get + 懒同步兜底 |


要点补充：

1. **BackendInfo**：路由权威落库，避免后续操作只知 ns/name、不知打哪套 Argo。
2. **Builder**：直投后若仍打 `elect`，会与新模型冲突或再次被代理。
3. **kubeClient**：不必改成 Registry 字段；复用 `GetWorkClusterK8sClient` 即可。
4. **Informer（推荐实现）**：把现有「单 `wfClientSet` + 单 Informer + JobController」按 Running WorkCluster **复制多份**；`Handle` / `SyncArgonJob` 复用。

```text
对每个 Running WorkCluster：
  kubeConfig → wfClientSet
  → SharedInformerFactory（Watch 该集群 Workflow）
  → NewJobController（同集群 wfClientSet，用于清 Finalizer）
  → 变更事件 → Handle → SyncArgonJob → 同一张 Job 表
```

```mermaid
flowchart LR
    WF0[master Workflow] --> I0[Informer-0]
    WF1[wc-01 Workflow] --> I1[Informer-1]
    WF2[wc-02 Workflow] --> I2[Informer-2]
    I0 --> H[Handle / SyncArgonJob]
    I1 --> H
    I2 --> H
    H --> DB[(argon_jobs)]
```



注意：Watch 与清 Finalizer 必须用**同集群** wfClient；集群变 Running 时可动态拉起对应 Informer。

### 2.3 建议优化

#### 优化 1：用 Registry 选 client，不改 Argo API 方法签名

核心：把「一个 `argoWfBackend`」换成「按 workCluster 取用的一组 client」；`CreateWorkflow` 等接口**参数不变**。

**argonJobServer结构体字段改造**

```go
// 改造前
argoWfBackend backends.ArgoWorkflowBackend

// 改造后：内部是 map[workCluster]ArgoBackend，对外只暴露 Get
argoRegistry backends.ArgoBackendRegistry
```

**调用（示意）**

```go
// 改造前：永远打向唯一 Argo
server.argoWfBackend.CreateWorkflow(ctx, ns, wf)

// 改造后：先按集群取出对应 client，再调原方法
backend, err := server.argoRegistry.Get(job.WorkCluster)
backend.CreateWorkflow(ctx, ns, wf)
```

不要改成给每个方法加 `workCluster` 参数（如 `CreateWorkflow(ctx, workCluster, ns, wf)`）——接口与 `argo.go` 实现可不动，业务侧只是多一步 `Get`。

#### 优化 2：配置键用「稳定名」，运行时用 UID

WorkCluster 在 DB 里主键是 **UID**，配置可读性要用 **name**（如 `master`、`tencent-tke-material`）。

建议：

```yaml
argoServers:
  master:
    url: argo-server.argo.svc:2746
    secure: false
  tencent-tke-material:
    url: argo-server.argo.svc.wc-01.example:2746
    secure: false
```

启动时：`name → opts` 建连；运行时：`workCluster UID → 查 DB 得 name → registry.Get(name/UID)`。  
**路由权威键仍建议用 UID**（与 `job.WorkCluster` 一致），ConfigMap 的 name 做映射别名。

兼容旧配置：若仍是单对象 `argoServer:`，自动等价为 `argoServers.master`。

#### 优化 3：Registry 放 backends 包，三处 Server 共用一份

当前 Job / CronJob / Workflow **各自** `NewArgoBackend`，会建 3 条到同一地址的连接。多集群后更应：

- 在 `argonserver.Run` **建一次** `ArgoBackendRegistry`
- 注入三个 Server

避免 N×3 连接浪费。

#### 优化 4：默认回落 master + 启动强校验

- `workCluster == ""` → 已有逻辑默认 `masterCluster`，Registry 必须保证 master 存在
- 启动时对 map 中每个 endpoint 做 Dial（或健康检查）；**缺失 master 直接 Fatal**（与现逻辑一致）
- 运行中 `Get` 不到 → 返回明确错误（集群未配置 Argo），避免静默打到 master

#### 优化 5：配置边界与重启影响

ConfigMap map **只管 Argo gRPC 地址**；WorkCluster DB **仍然保留**（kubeConfig、集群状态等）。新增集群 = 注册 WorkCluster **且** 在 `argoServers` 补一条；改地址需重启 Argon（现网启动时读一次 ConfigMap）。

重启 Argon：**已提交、在集群内执行的长任务不受影响**（由各集群 Argo Controller 继续推进）；仅管控面（新建/暂停/查状态等）在重启窗口短暂不可用。

---

## 三、方案变种（仅供参考）：Argo URL 写入 WorkCluster DB

把 Argo 地址存进 WorkCluster 表字段，请求时仍从本地缓存取 client；缓存未命中再读库建连一次。

要点：

1. `WorkClusterSpec` 增加 `ArgoServer` 字段；集群注册时一并写入 URL
2. 调用方式与 A 相同：`registry.Get(workCluster).CreateWorkflow(...)`
3. 新增/变更集群地址走 DB 更新 + 缓存失效，**一般无需重启 Argon**
4. WorkCluster 表本身 A/B 都保留，B 并不另起一套 client 机制

结论：在 Argon **唯一控制面、WorkCluster 数量有限** 的前提下，**进程内 Registry + ConfigMap 多地址** 复杂度最优。

---

## 四、其他实现路径


| 路径                                    | 思路                                                 | 评价                                                                               |
| ------------------------------------- | -------------------------------------------------- | -------------------------------------------------------------------------------- |
| **服务注册发现**（Consul/Nacos/K8s Endpoint） | Argo 上线自注册，Argon Watch 刷新 client                   | 集群数通常个位数、变更低频；引入注册中心对当前问题过重；Argon 已有 WorkCluster 生命周期，再叠一层发现重复                   |
| **中间件路由代理**                           | Argon → 统一 Proxy → 按 header/`workCluster` 转发各 Argo | 多一跳延迟与故障面；Proxy 需理解全部 Argo gRPC；鉴权/流式（Watch/Logs）复杂；解耦收益在「多调用方」时才明显，Argon 是唯一调用方 |
| **直接 K8s client 写各集群 Workflow CR**    | 绕过 Argo Server                                     | 放弃现有 gRPC 封装与 Lint/Logs API，改动更大，不推荐                                             |


结论：在 Argon **唯一控制面、WorkCluster 数量有限** 的前提下，**进程内 Registry 直连各 Argo Server** 仍是最优复杂度。

---

## 五、最小改造清单


| 优先级 | 项                                    | 说明                        |
| --- | ------------------------------------ | ------------------------- |
| P0  | `ArgoBackendRegistry`                | 启动自 ConfigMap 填充；接口方法不改签名 |
| P0  | `BackendInfo.WorkCluster`            | 后续操作路由依据                  |
| P0  | Job/Cron 创建与控制面调用点                   | `Get(job.WorkCluster)`    |
| P0  | 去掉 Admiralty 注入                      | Builder + WorkCluster 注册  |
| P1  | 日志/Event 走 `GetWorkClusterK8sClient` | 与 Argo 路由同键               |
| P1  | 多集群 Informer 或强化懒同步                  | 状态回写闭环                    |
| P2  | Lint 策略                              | 建议跟目标集群，避免版本漂移            |


### 推荐调用时序

```mermaid
sequenceDiagram
    participant API as JobServer
    participant Reg as ArgoBackendRegistry
    participant A as 目标 Argo
    participant DB as MySQL

    API->>API: workCluster 默认/校验
    API->>Reg: Get(workCluster)
    Reg-->>API: ArgoBackend
    API->>A: CreateWorkflow
    A-->>API: name/ns
    API->>DB: BackendInfo{name, ns, workCluster}
    Note over API,DB: 之后 Suspend/Get/Log 均用 BackendInfo.WorkCluster → Get()
```



```go
type ArgoBackendRegistry interface {
    Get(workClusterUID string) (ArgoBackend, error)
    Default() ArgoBackend // master
}
```

---

## 五、结论

1. **采用 ConfigMap** `argoServers` **map + 启动全量建连 + Registry 按** `workCluster` **取用**，不改造 WorkCluster DB 存 Argo URL。
2. 用 **Registry 选 Backend**，勿给每个 gRPC 方法加 workCluster 参数；补齐 BackendInfo / 日志 / Informer，去掉 Admiralty。
3. 改路由配置需重启 Argon，**不影响已在跑的业务工作流**；服务发现 / 中间件代理不作为当前路径。

