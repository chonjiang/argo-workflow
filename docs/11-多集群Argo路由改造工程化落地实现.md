# 多集群 Argo 路由改造工程化落地实现

> 设计依据：[`docs/08-多集群Argo路由改造方案设计.md`](08-多集群Argo路由改造方案设计.md)。  
> 工程仓库：Argon（`git.imgo.tv/playtech/mediacloud/argon`，路径以仓库内相对路径为准）。  
> 目标：按 `workCluster` 将 Workflow **直投**到目标集群 Argo。
---

## 1. 目标与边界

| 项 | 说明 |
|----|------|
| 做什么 | ConfigMap 多 Argo 地址 + 进程内 Registry；按 workCluster 路由；BackendInfo 记录执行集群 |
| 不做 | Admiralty Pod 跨集群；Argon DB 扇出对账（属同步项目）；热更新 Registry |

```mermaid
flowchart LR
    CM["ConfigMap argoServers"] --> Boot["启动建连"]
    Boot --> Reg["ArgoBackendRegistry"]
    Job["Job / Cron / Lint"] -->|"Get(workCluster UID)"| Reg
    Reg --> A0["master Argo"]
    Reg --> A1["工作集群 Argo"]
```

---

## 2. 阶段划分

| 阶段 | 内容 | 产出 |
|------|------|------|
| **P0** | `argoServers` + Registry + `BackendInfo.WorkCluster` + Job 主路径 | Create/Get/Suspend/Retry/Delete 可打到指定集群 |
| **P1** | CronJob / Lint；去 Admiralty 注入；日志/Pod/Event 按集群；多集群 Workflow Informer | 控制面与状态同步完整 |
| **P2** | 灰度直投；新集群不再装 Admiralty；在途任务结束后下线 Admiralty | 生产切换完成 |

---

## 3. 配置改造

**文件：** `config/config.go`、`config/controller.go`  
**样例：** `manifests/argon/argon-in-k8s.yaml`、`.prompts/references/argon-server-configmap.yaml`

### 3.1 结构体

```go
// Config 增加（与旧字段并存）
ArgoServers map[string]ArgoServerOpts `json:"argoServers,omitempty"`
// 保留兼容
ArgoServerOpts *ArgoServerOpts `json:"argoServer,omitempty"`
```

### 3.2 加载规则

| 规则 | 行为 |
|------|------|
| 仅有旧键 `argoServer` | 视为 `argoServers["master"]` |
| 同时存在 | 以 `argoServers` 为准；若无 `master` 且有旧键，则旧键补为 master |
| 必须有 `master` | 否则启动 Fatal |
| map 的 key | WorkCluster **Name**；运行时查 DB 得 UID，Registry 按 **UID** 索引 |

### 3.3 ConfigMap 示例

```yaml
argoServers:
  master:
    url: argo-server.argo.svc:2746
    secure: false
    insecureSkipVerify: true
  tencent-tke-material:          # = WorkCluster.Name
    url: argo-server.argo.svc:2746
    secure: false
    insecureSkipVerify: true
```

改地址需**重启 Argon**；在途任务不中断。

**命名约定：** `argoServers` 的 key 与同步组件 ConfigMap 中的 `clusters` key / Secret `cluster-id` 建议统一为 WorkCluster.Name；Job / BackendInfo / Registry 运行时使用 UID。

---

## 4. ArgoBackendRegistry

**新建：** `server/backends/registry.go`  
**已有：** `server/backends/argo.go`（`ArgoBackend` / `NewArgoBackend` 接口与实现可不变）

```go
type ArgoBackendRegistry interface {
    Get(workClusterUID string) (ArgoBackend, error)
    Default() ArgoBackend // master
}
```

启动时：读 `argoServers` → 按 Name 查 WorkCluster 得 UID → `NewArgoBackend` → `map[UID]`；master 必须建连成功。

| 约定 | 说明 |
|------|------|
| `Get("")` / 未知 UID | 返回 error（Create 前应已校验 Running） |
| 旧任务无 `BackendInfo.WorkCluster` | 调用方 fallback：`job.WorkCluster`，再空则 `Default()` |
| 建连时机 | 仅启动期，请求路径不再 `NewArgoBackend` |

**注入：** `server/apiserver/argonserver.go`  
- `Run()` 构建 Registry  
- `newGRPCServer()`：`NewArgonJobServer` / `NewCronJobServer` / `NewWorkflowServer` 改传 Registry  
- `iamserver.go` 若建 Argo client，同样改

---

## 5. BackendInfo 落库

**文件：** `pkg/apis/core/v1alpha1/job_types.go`、`generated.proto`（改后 regen）

```go
type BackendInfo struct {
    Namespace   string
    Name        string
    WorkCluster string // 新增：执行集群 UID
}
```

**写入：** `server/job/job_server.go` — `CreateArgonJob`（及 Retry 等重写 BackendInfo 处）：

```go
job.BackendInfo = &v1alpha1.BackendInfo{
    Name:        argoWorkflow.Name,
    Namespace:   backendNamespace,
    WorkCluster: job.WorkCluster,
}
```

Cron（`CronJobSpec` 已含 `WorkCluster`）创建成功后同样写入。

---

## 6. Job / Cron / Lint 路由

### 6.1 Job

**文件：** `server/job/job_server.go`  
**字段：** `argoWfBackend` → `argoRegistry`

```text
resolveBackend(job) =
  BackendInfo.WorkCluster → 否则 job.WorkCluster → 否则 Default()
```

| 操作 | 入口 | 改法 |
|------|------|------|
| Create | `CreateArgonJob` | `registry.Get(job.WorkCluster)` |
| Get WF | `getJobBackendWorkflow` | resolveBackend |
| Suspend / Retry / Delete | 对应方法 | 同上；Delete 的 Finalizer 用**执行集群** wfClientset |
| Pod 日志流 | `GetArgonJobPodLog` → `WorkflowLogs` | 同上 |
| Pod List / GetLogs / Events | `getArgonJobPodList` 等 | `GetWorkClusterK8sClient`（`server/common/util.go`） |

### 6.2 CronJob / Lint

| 模块 | 路径 | 改法 |
|------|------|------|
| CronJob | `server/cronjob/cron_job_server.go` | Registry + `CronJob.WorkCluster` |
| Lint | `server/workflow/workflow_server.go` | 建议 `Get(目标 workCluster)` |

---

## 7. 多集群 Workflow Informer

**文件：** `server/controller/controller.go` — `StartControllers`  
**现状：** 单一主集群 `wfClientSet` + 一套 Informer。

**改法：**

1. 列出 `Phase=Running` 的 WorkCluster  
2. 每集群：kubeconfig → `wfclientset` → InformerFactory → `NewJobController`（Handle 复用）  
3. master 用现有 client  
4. 各 Informer Start + Controller Run  

Delete 去 Finalizer：按 `BackendInfo.WorkCluster` 取对应集群 wf client。

---

## 8. 去掉 Admiralty 直投注入

| 位置 | 改法 |
|------|------|
| `server/backends/argo_workflow_builder.go` — `BuildArgoWorkflowFromJob` | 删除/跳过 elect 注解及 Admiralty 相关 NodeSelector/SchedulerName |
| `server/controller/workcluster/` | 直投路径不再自动安装 Admiralty |
| `server/common/k8s.go` — `CreateK8sNamespace` | 去掉对 `multicluster-scheduler: enabled` 的依赖；同步用 label 由同步项目约定，Argon 侧衔接见该项目文档 |

业务制品仍由 Builder 内嵌 S3/HTTP，不要求各集群配 `artifactRepository`。

---

## 9. 开发任务拆分

| ID | 任务 | 主要文件 |
|----|------|----------|
| R1 | `argoServers` + 兼容旧键 | `config/config.go`, manifests |
| R2 | `ArgoBackendRegistry` + 启动建连 | `server/backends/registry.go` |
| R3 | apiserver 注入 Registry | `server/apiserver/argonserver.go` |
| R4 | `BackendInfo.WorkCluster` + proto regen | `job_types.go`, proto |
| R5 | Job 全生命周期路由 | `server/job/job_server.go` |
| R6 | Pod/Event 用 `GetWorkClusterK8sClient` | 同上 |
| R7 | CronJob + Lint | `cron_job_server.go`, `workflow_server.go` |
| R8 | 多集群 Informer + Finalizer client | `controller/controller.go` |
| R9 | Builder 去 Admiralty 注入 | `argo_workflow_builder.go`, `k8s.go` |
| R10 | WorkCluster 注册不再装 Admiralty | `workcluster/*` |
| R11 | 灰度直投与下线 Admiralty | 运维 / 联调 |

---

## 10. 验收

| 场景 | 期望 |
|------|------|
| workCluster=master | WF 在主集群；状态/日志正常 |
| workCluster=工作集群 | WF 仅在目标集群；无 Admiralty proxy；TaskResult 同集群闭环 |
| Suspend / Retry / Delete / 日志 / Event | 无串集群 |
| 无 BackendInfo.WorkCluster 旧任务 | fallback 约定明确（master 或 job.WorkCluster） |
| 改 `argoServers` 后重启 | 在途任务不中断；新任务走新地址 |

---

## 11. 风险与约定

| 项 | 约定 |
|----|------|
| 旧 Job | 无 `BackendInfo.WorkCluster` 时 fallback；必要时提示重建 |
| Registry 键 | 配置用 Name，运行时用 UID |
| 与同步项目 | 直投前确认目标集群 backend ns 资源已就绪（见 docs/12） |

---

## 12. 结论

在 Argon 内落地 **ConfigMap `argoServers` + `ArgoBackendRegistry` + `BackendInfo.WorkCluster`**，按 UID 路由 Job/Cron/Lint，补齐多集群 Informer 与 kube 查询，并去掉 Admiralty 直投注入。对外 API 保持稳定，按 P0→P1→P2 分阶段交付。
