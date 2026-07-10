# Argon 平台对 Argo Workflows 调用依赖盘点

> **目的**：在 Argo Workflows 完成 v3.7 升级后，全面盘点 Argon 应用层对 Argo 的依赖面，明确哪些功能、哪些代码路径、哪些 Argo 特性需要重点验证兼容性，作为测试方案设计的依据。
>
> **依赖版本**：`github.com/argoproj/argo-workflows/v3 v3.1.3`（Argon 侧 SDK，未随集群升级而变更，兼容性结论见 `output-4-sdk兼容性分析.md`）

---

## 一、Argon 产品架构与核心概念回顾

Argon（氩云）是芒果 TV 自研的异构混合云算力平台，以 **Argo Workflows** 作为底层工作流编排引擎。整体分层：

```
用户界面（可视化编辑器 / API）
        ↓
   Argon 后端服务（Workspace / Namespace 租户体系）
        ↓  Builder 编译 + gRPC 调用
   Argo Workflows（Workflow / CronWorkflow CRD）
        ↓
   Kubernetes 集群（多 WorkCluster，含跨集群调度）
```

### 1.1 核心实体与 Argo 的映射关系

| Argon 概念 | 说明 | 对应 Argo 对象 |
|---|---|---|
| Workspace / Namespace | 租户与项目隔离单元 | 对应独立 K8s Backend 命名空间（`one-to-one` 模式） |
| Workflow（工作流模板） | 用户设计的 DAG 编排定义（Nodes + Edges） | 编译为 `Workflow.Spec.Templates`（DAG） |
| WorkflowVersion / ClusterWorkflow | 工作流版本快照 / 发布后的市场模板 | 存于 Argon DB，**不**写入 Argo `WorkflowTemplate`/`ClusterWorkflowTemplate` |
| Job（任务） | 工作流的一次运行实例 | Argo `Workflow` CR |
| CronJob（定时任务） | 按 cron 触发的任务 | Argo `CronWorkflow` CR |
| WorkflowNode（节点） | DAG 基本执行单元 | Argo `Template`（container 类型）+ `DAGTask` |
| WorkCluster（工作集群） | 多集群调度目标 | 编译为 `NodeSelector`/`Tolerations`/`SchedulerName` |
| BuildJob / BuildWorkflow | 镜像构建任务与模板 | **走 Tekton，与 Argo 无关** |
| ArgonServing | 在线推理服务 | **走 Knative，与 Argo 无关** |

> 关键说明：BuildJob/BuildWorkflow（Tekton）与 ArgonServing（Knative）两大模块与本次 Argo 升级**无关**，不纳入本次测试范围。

### 1.2 当前部署架构约束

- `BackendOpts.mode` 生产路径仅支持 **`one-to-one`**（每个 Namespace 对应独立 Argo Backend 命名空间）；`all-in-one` 模式在服务启动时直接 `log.Fatal`，代码层面不支持。
- Argon 与 Argo Server 之间为**单一 gRPC 连接**（`config.ArgoServerOpts` → `backends.NewArgoBackend()`）；多 WorkCluster 场景**不**切换 Argo 连接，仅在 Builder 层向 Workflow Spec 注入调度相关字段。

---

## 二、产品功能模块 → Argo 依赖分级

| 依赖等级 | 说明 | 涉及模块 |
|---|---|---|
| **强依赖**（直接调用 Argo gRPC API） | 功能不可用则直接报错/失败 | Job 全生命周期、CronJob 管理、Workflow Lint |
| **编译期依赖**（Builder 组装 Argo CRD 字段，非运行时调 API） | 字段语义随 Argo CRD 版本变化而变化 | Workflow/Node 编排、Image、Volume/Storage、WorkCluster 调度、Pulsar Sidecar |
| **间接依赖**（不直接调 Argo，但为强依赖模块提供输入） | 本身升级无风险，但需保证产出数据格式正确 | Image、Volume、Storage、ImageSecret、Namespace |
| **不依赖** | 与本次升级无关 | BuildJob/BuildWorkflow（Tekton）、ArgonServing（Knative）、IAM、User、Quota、Message、Monitor、Workspace/Namespace 成员体系 |

### 2.1 完整功能模块清单

| 产品功能模块 | gRPC Service | Server 实现文件 | Argo 依赖等级 |
|---|---|---|---|
| Job 任务 | `ArgonJobService` | `server/job/job_server.go` + `server/controller/job.go` | **强依赖** |
| CronJob 定时任务 | `CronJobService` | `server/cronjob/cron_job_server.go` | **强依赖** |
| Workflow 模板 | `WorkflowService` | `server/workflow/workflow_server.go` | **强依赖**（Lint）+ 编译期依赖 |
| ClusterWorkflow 市场 | `ClusterWorkflowService` | `server/clusterworkflow/cluster_workflow_server.go` | 不依赖（只读 DB） |
| WorkCluster 工作集群 | `WorkClusterService` | `server/workcluster/workcluster_server.go` | 编译期依赖 |
| Namespace 命名空间 | `NamespaceService` | `server/namespace/namespace_server.go` | 间接依赖 |
| Image / ClusterImage | `ArgonImageService` / `ClusterImageService` | `server/image/`、`server/clusterimage/` | 间接依赖 |
| Volume 数据卷 | `VolumeService` | `server/volume/volume_server.go` | 间接依赖 |
| Storage 存储 | `StorageService` | `server/storage/storage_server.go` | 间接依赖 |
| ImageSecret / SourceHost | 对应 Service | `server/imagesecret/`、`server/sourcehost/` | 间接依赖 |
| BuildJob / BuildWorkflow | 对应 Service | `server/buildjob/`、`server/buildworkflow/` | **不依赖**（Tekton） |
| ArgonServing | `argonServingService` | `server/argonserving/` | **不依赖**（Knative） |
| Workspace / Quota / IAM / User / Message / Monitor / 成员体系 | 对应 Service | 各自目录 | **不依赖** |

---

## 三、涉及 Argo 调用的代码清单

| 文件路径 | 所属模块 | 调用的 Argo 方法 / 类型 |
|---|---|---|
| `server/backends/argo.go` | Argo 封装层 | 全部 Workflow/CronWorkflow/WorkflowTemplate/ClusterWorkflowTemplate gRPC 方法（详见下表） |
| `server/backends/argo_workflow_builder.go` | Argo 构建层 | `v1alpha1.Workflow/CronWorkflow/Template/DAGTask/Artifact` 等 CRD 类型构造 |
| `server/job/job_server.go` | Job 业务 | `CreateWorkflow`、`GetWorkflow`、`ListWorkflows`、`DeleteWorkflow`、`Suspend/Resume/Stop/Terminate/RetryWorkflow`、`WatchWorkflowEvents`、`WorkflowLogs` |
| `server/cronjob/cron_job_server.go` | CronJob 业务 | `Create/Get/Update/Delete/Suspend/Resume CronWorkflow`、`GetWorkflow` |
| `server/workflow/workflow_server.go` | Workflow 定义 | `LintWorkflow` + `BuildArgoWorkflowFromWorkflow` |
| `server/controller/job.go` | 状态同步 Controller | client-go `ArgoprojV1alpha1().Workflows().Update/Delete` + Workflow Informer 监听 |
| `server/controller/controller.go` | Controller 启动 | `wfextv.NewSharedInformerFactory`（Workflow Informer 工厂） |
| `server/common/k8s.go` | 公共方法 | client-go `Workflows().Patch`（清理 finalizer） |
| `server/common/minio.go` | 归档 | `argov1alpha1.Workflow`（序列化 `Status` 归档到对象存储） |
| `persist/sqldb/job.go` | 持久化同步 | `argov1alpha1.Workflow`（`SyncArgonJob`） |

**易混淆但不直接依赖 Argo 的模块**：`server/buildjob/`、`server/common/buildjob.go`（走 Tekton）；`server/workcluster/`（仅 DB CRUD，实际调度注入在 Builder 中）；`server/clusterworkflow/`（Argon 自有元数据表，不调用 Argo 原生模板 API）。

### 3.1 `argo.go` 封装的 Argo gRPC 方法一览

| 服务 | 方法 | 上层是否实际调用 |
|---|---|---|
| WorkflowService | `CreateWorkflow` / `GetWorkflow` / `ListWorkflows` / `DeleteWorkflow` | ✅ 使用中 |
| WorkflowService | `SuspendWorkflow` / `ResumeWorkflow` / `RetryWorkflow` / `TerminateWorkflow` / `StopWorkflow` | ✅ 使用中 |
| WorkflowService | `LintWorkflow` | ✅ 使用中 |
| WorkflowService | `WatchEvents` | ✅ 使用中（`job_server.go` WatchEvents） |
| WorkflowService | `WorkflowLogs` | ✅ 使用中（`GetArgonJobPodLog`） |
| WorkflowService | `WatchWorkflows` | ⚠️ **已封装未使用**（实际状态同步走 client-go Informer） |
| WorkflowService | `SubmitWorkflow` | ⚠️ **已封装未使用** |
| CronWorkflowService | `Create/Get/Update/Delete/Suspend/Resume CronWorkflow` | ✅ 使用中 |
| CronWorkflowService | `ListCronWorkflows` / `LintCronWorkflow` | ⚠️ **已封装未使用** |
| WorkflowTemplateService | 全部 6 个方法 | ⚠️ **已封装未使用**（模板走 Argon DB + 运行时内联编译，不用 Argo 原生模板对象） |
| ClusterWorkflowTemplateService | 全部 6 个方法 | ⚠️ **已封装未使用** |

> 标注为"已封装未使用"的接口本次升级验证优先级较低（P3），但建议保留验证以防未来启用。

---

## 四、用户 API → Argon Server → Argo 调用链路

### 4.1 Job 生命周期（`ArgonJobService`）

| 业务场景 | 调用链路 |
|---|---|
| 创建 Job | `CreateArgonJob` → 校验 → `BuildArgoWorkflowFromJob` → `CreateWorkflow` → 写 DB（失败回滚 `DeleteWorkflow`） |
| 重新提交 | `ReSubmitArgonJob` → 清 finalizer（client-go Patch）→ `DeleteWorkflow` → `BuildArgoWorkflowFromJob` → `CreateWorkflow` |
| 查询（DB 视角） | `GetArgonJob` / `ListArgonJobs` / `ListArgonJobStats` → 仅查 DB |
| 查询（后端实时视角） | `GetArgonJobDetail` / `GetArgonJobBackend` → `GetWorkflow`（失败降级到 MinIO 归档对象） |
| 暂停 / 恢复 | `SuspendArgonJob` / `ResumeArgonJob` → `SuspendWorkflow` / `ResumeWorkflow` |
| 停止 / 终止 / 重试 | `StopArgonJob` → `StopWorkflow`；`TerminateArgonJob` → `TerminateWorkflow`；`RetryArgonJob` → `RetryWorkflow` |
| 删除 | `DeleteArgonJob` → 清 finalizer → `DeleteWorkflow` → DB 删除 + MinIO 清理 |
| Pod 日志（流式） | `GetArgonJobPodLog` → `WorkflowLogs`（gRPC stream） |
| 聚合日志 | `GetArgonJobLog` → Elastic/Loki/K8s Pod Logs，**不经过** Argo |
| 事件 Watch（流式） | `WatchEvents` → `WatchWorkflowEvents`（映射 Argo `WatchEvents`） |

**Controller 异步状态同步链路**：`Workflow Informer` → 过滤 `build-from-job-*` → `SyncArgonJob` → 完成时归档到 MinIO → 清理 finalizer → 按需 `Delete` → 发布 PubSub 事件。

### 4.2 CronJob 管理（`CronJobService`）

| 业务场景 | 调用链路 |
|---|---|
| 创建 | `CreateCronJob` → `BuildArgoCronWorkflowFromCronJob` → `CreateCronWorkflow` |
| 查询 / 详情 / 后端 | `GetCronJob(Detail/Backend)` → `GetCronWorkflow` |
| 更新 | `UpdateCronJob` → 重新构建 → `UpdateCronWorkflow` |
| 暂停 / 恢复 | `SuspendCronJob` / `ResumeCronJob` → `SuspendCronWorkflow` / `ResumeCronWorkflow` |
| 查看当前 Active 实例 | `GetCronJobActive` → `GetCronWorkflow` → `GetWorkflow`（取 status.active） |
| 删除 | `DeleteCronJob` → `DeleteCronWorkflow` |

### 4.3 Workflow 定义与校验（`WorkflowService`）

| 业务场景 | 调用链路 |
|---|---|
| 创建 / 更新 | `Create/UpdateWorkflow` → `BuildArgoWorkflowFromWorkflow` → `LintWorkflow`（Argo 侧语法校验）→ 存 DB |
| 独立 Lint | `LintWorkflow` API → 同上 Builder + Lint 流程 |
| 版本 / 发布 | `CreateWorkflowVersion` / `PublishWorkflowVersion` → 仅 DB 操作，不调用 Argo |

### 4.4 多集群调度（WorkCluster）

`workcluster_server.go` 仅做 WorkCluster 元数据 CRUD；实际调度生效点在 `BuildArgoWorkflowFromJob`：当 `job.WorkCluster != masterCluster` 时，向 Workflow 注入 `Spec.NodeSelector`、模板级 `Tolerations`/`Annotations`、`Spec.SchedulerName`。

---

## 五、高风险 Argo 特性使用位置

以下特性在 v3.7 及后续版本中存在行为变更风险（详见 `output-1-版本梳理小结.md`、`output-4-sdk兼容性分析.md`），需重点回归：

| 特性 | 代码位置 | 说明 | 风险来源 |
|---|---|---|---|
| **`When` 条件表达式** | `argo_workflow_builder.go:710,735` | Node.When → `DAGTask.When` | v3.7.15+ 跳过节点输出参数解析行为变更 |
| **`WithParam` fan-out** | `argo_workflow_builder.go:769` | 循环边 → `DAGTask.WithParam` + `{{item}}` | 同上，fan-out 产生的跳过/省略节点 |
| **S3Artifact** | `argo_workflow_builder.go:1188-1207` | Storage 参数 → `S3Artifact` | Artifact 相关字段跨版本兼容性 |
| **HTTPArtifact** | `argo_workflow_builder.go:1213-1223` | URL 参数 → `HTTPArtifact` | v3.3 起 HTTP Artifact 无 scheme 默认改为 https |
| **PodSpecPatch** | `argo_workflow_builder.go:1513-1556` | Job 级 Resources JSON Patch 覆盖 | Emissary executor RBAC 依赖 |
| **RetryStrategy** | `argo_workflow_builder.go:624-636` | Node 重试配置映射 | - |
| **PodGC** | `argo_workflow_builder.go:1137-1144,1681-1688` | 4 种 GC 策略 | v3.6 并行 Pod 删除机制变更 |
| **TTLStrategy** | `argo_workflow_builder.go:1150-1159,1694-1703` | 失败/成功 TTL 配置 | - |
| **NodeSelector / Tolerations / Affinity** | `argo_workflow_builder.go:349-354,1123-1125,1561,1593,1602` | 多集群调度 + GPU 调度 | 结合 Admiralty 跨集群调度，需重点验证 |
| **Sidecar（Pulsar Agent）** | `argo_workflow_builder.go:357-405` | MessageAgent 节点注入 sidecar | UserContainer 结构跨版本兼容性 |
| **子工作流内联** | `argo_workflow_builder.go:157-255` | 递归展开子 Workflow 模板并 flatten 合并 | DAG 模板数量膨胀，需验证大规模模板解析性能（v3.6 已优化） |
| **Exit Handler** | `argo_workflow_builder.go:642-644` | `Spec.OnExit` | - |
| **Executor 依赖（RBAC）** | 集群侧配置，非 Argon 代码 | Emissary executor 权限 `create workflowtaskresults` | v3.3 起权限模型变更，v3.4 起强制 Emissary |

---

## 六、需重点关注的 v3.7 行为变更（结合 output-4 分析）

| 变更项 | 对应 Argon 代码路径 | 影响判断 |
|---|---|---|
| 跳过/省略节点输出参数解析变更（v3.7.15+） | `When` 条件分支 + `WithParam` fan-out 场景下的参数传递（`argo_workflow_builder.go` DAGTask 构造区域） | **需重点验证**：若下游节点引用被跳过节点的输出参数且无默认值，行为从"卡住"变为"报错终止" |
| `podPriority` / `Template.priority` 字段移除 | Argon 使用 `WorkflowSpec.Priority`（不同字段） | 不受影响，但需回归确认 |
| RBAC 权限变更（`patch pods` → `create workflowtaskresults`） | 集群侧 ServiceAccount 配置 | 需确认集群侧已配置，Argon 代码无需改动 |
| 归档 Workflow 检索行为变更 | `GetArgonJobBackend` 降级逻辑、`GetCronJobActive` | 轻微影响，需验证多次重试场景下查询结果 |
| Artifact HTTP 默认 scheme 变更（v3.3 起） | `parseURLParameter`（`argo_workflow_builder.go:1213-1223`） | 需验证无 scheme 的 URL 参数行为 |

---

## 七、总结

1. **强依赖 Argo 的核心链路**是 Job 全生命周期管理与 CronJob 调度，测试资源应优先向这两大模块倾斜。
2. **Builder 编译期依赖**（`argo_workflow_builder.go`）承载了绝大多数与 Argo CRD 字段直接绑定的逻辑，是本次升级兼容性验证的核心对象。
3. **已封装未使用的 Argo API**（WorkflowTemplate/ClusterWorkflowTemplate/SubmitWorkflow/WatchWorkflows）优先级较低，可放在回归测试末尾覆盖。
4. **BuildJob/BuildWorkflow（Tekton）与 ArgonServing（Knative）不在本次测试范围内**。
5. 具体测试用例设计见配套文档《Argon 平台测试方案》。
