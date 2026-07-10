# Argon 平台 SDK 兼容性分析报告

> **背景**：Argon 平台当前基于 `github.com/argoproj/argo-workflows/v3 v3.1.3` SDK 构建，集群 argo-workflow 组件计划从 **v3.3.6** 升级至 **v3.7.x**。本文分析升级后是否可以继续使用现有 SDK 版本，以及需要关注的变更点。

---

## 一、结论

**可以继续使用 v3.1.3 SDK，无需修改 Go 代码，但须完成服务端配置和运行时行为验证。**

---

## 二、gRPC 协议层兼容性

### 2.1 Go 模块路径不变

v3.1.3 和 v3.7 均使用相同的 Go 模块路径，无需修改任何 `import` 语句：

```
github.com/argoproj/argo-workflows/v3
```

### 2.2 所有使用中的 gRPC 方法在 v3.7 中全部保留

基于对 `server/backends/argo.go` 的分析，Argon 共调用了以下 gRPC 服务方法，经对照 [v3.7 workflow.proto](https://raw.githubusercontent.com/argoproj/argo-workflows/release-3.7/pkg/apiclient/workflow/workflow.proto) 验证，全部保留：

| 服务 | 方法 | v3.7 状态 |
|---|---|---|
| WorkflowService | `CreateWorkflow` | ✅ 保留 |
| WorkflowService | `GetWorkflow` | ✅ 保留 |
| WorkflowService | `ListWorkflows` | ✅ 保留（新增可选过滤字段） |
| WorkflowService | `DeleteWorkflow` | ✅ 保留 |
| WorkflowService | `SuspendWorkflow` | ✅ 保留 |
| WorkflowService | `ResumeWorkflow` | ✅ 保留 |
| WorkflowService | `RetryWorkflow` | ✅ 保留 |
| WorkflowService | `TerminateWorkflow` | ✅ 保留 |
| WorkflowService | `StopWorkflow` | ✅ 保留 |
| WorkflowService | `LintWorkflow` | ✅ 保留 |
| WorkflowService | `SubmitWorkflow` | ✅ 保留 |
| WorkflowService | `WatchWorkflows` | ✅ 保留 |
| WorkflowService | `WatchEvents` | ✅ 保留 |
| WorkflowService | `WorkflowLogs` | ✅ 保留 |
| CronWorkflowService | 全部 8 个方法 | ✅ 保留 |
| WorkflowTemplateService | 全部 6 个方法 | ✅ 保留 |
| ClusterWorkflowTemplateService | 全部 6 个方法 | ✅ 保留 |

### 2.3 Proto3 向后兼容性保证

v3.7 在 `ListWorkflows` 请求消息中新增了 `nameFilter`、`createdAfter`、`finishedBefore` 三个可选字段。依据 Proto3 规范，旧客户端发送时这些字段为空值，服务端按空值处理，完全兼容。

---

## 三、v3.3.6 → v3.7 Breaking Changes 对 Argon 的影响分析

> **说明**：当前集群版本为 v3.3.6，v3.3 的所有变更已在现有集群中生效（包括 RBAC 权限模型变更、ConfigMap 废弃配置项移除等），**不再属于本次升级的操作项**。以下仅列出 v3.4 及之后引入的变更。

### 3.1 v3.7 直接引入的变更

| 变更项 | Argon 是否受影响 | 说明 |
|---|---|---|
| `spec.podPriority` 和 `template.priority` 字段删除（在 v3.6 deprecated） | ✅ **不受影响** | Argon builder 使用 `WorkflowSpec.Priority`（工作流调度优先级），与被删除的 `podPriority`（Pod K8s 优先级整数字段）是两个不同字段，前者在 v3.7 中仍存在 |
| `template.priority` 整数字段删除 | ✅ **不受影响** | builder 未设置 Template 级别 priority 整数 |
| Prometheus 指标 UTF-8 命名校验变更 | ⚠️ **监控侧** | 自定义指标名中含 `.` 或 `-` 的将不再被替换为下划线，需检查 Dashboard/Alert；如需保留旧行为可设置 `PROMETHEUS_LEGACY_NAME_VALIDATION_SCHEME=true` |
| 自定义 counter 指标类型变更 | ⚠️ **监控侧** | `Float64ObservableUpDownCounter` → `Float64ObservableCounter`，Prometheus 中类型变为 `counter`，带 `_total` 后缀 |
| `pods_total_count` 指标类型变更 | ⚠️ **监控侧** | 从 `gauge` 改为 `counter`（带 `_total` 后缀），使用 `rate()`/`increase()` 查询 |
| Docker Hub 镜像停用 | ⚠️ **部署侧** | argoexec / workflow-controller 等镜像须改从 `quay.io/argoproj/` 拉取，原 `argoproj/` 前缀将拉取失败 |
| 归档 Workflow 按 namespace+name 检索行为变更 | ⚠️ **轻微** | 存在多条重试记录时，现在返回最新记录而非报错。如代码依赖该错误分支需调整；Argon 的 `GetArgonJobBackend` 降级逻辑需验证 |
| 参数覆盖行为修正 | ⚠️ **轻微** | WorkflowTemplate 参数同时设置 `value` 和 `valueFrom.configMapKeyRef` 时，`value` 现在优先生效；按需检查是否依赖旧行为 |
| **跳过/省略节点输出参数解析变更** | ⚠️ **需重点验证** | `when` 条件为假的节点，其输出参数若无 `valueFrom.default` 或消费方无 `default`/`??` 兜底，引用者**直接报终止错误**而非卡住（WFE 停止 requeue）。Argon 大量使用 `When` 条件和 `WithParam` fan-out，**升级前必须在测试环境全面验证** |
| **expression 输出参数求值为 `nil` 时报错** | ⚠️ **需重点验证** | `outputs.parameters[*].valueFrom.expression` 求值为 `nil` 时（如 map 缺 key、`find()` 无匹配），以前产生空字符串 `""`，现在**直接失败节点**，除非声明了 `valueFrom.default` 或表达式用 `??` 兜底。需排查 builder 中所有 expression 用法 |

### 3.2 从 v3.3.6 到 v3.7 累积的服务端变更

| 版本 | 变更项 | Argon 是否受影响 | 说明 |
|---|---|---|---|
| **v3.4** | **非 Emissary executor 全部移除** | ⚠️ **必须处理** | docker、k8sapi、pns、kubelet executor 均已移除，须确认集群 `workflow-controller-configmap` 已配置 Emissary executor，并移除 `containerRuntimeExecutors`/`containerRuntimeExecutor` 相关配置 |
| **v3.4** | Emissary entrypoint 自动查找，`images[*].args` 字段移除 | ⚠️ **需确认** | 如 ConfigMap 中存在 `containerRuntimeExecutors` 且使用了 `args` 字段（非 `entrypoint`），controller 启动时会报错。目前生产 ConfigMap 如有此配置需清理 |
| **v3.4** | controller 配置非法时启动失败（不再静默忽略） | ℹ️ **利好** | ConfigMap 配置错误将在启动时即报错，有助于提前发现问题 |
| **v3.4** | 归档 Workflow 索引优化 | ℹ️ **注意** | 若归档表数据量大，升级时自动建索引耗时可能较长 |
| **v3.5** | 无 Breaking Changes | ✅ 无影响 | `/api/v1/workflows` 现同时返回归档 Workflow（加法变更，兼容） |
| **v3.6** | 旧版不安全 pod patch 兜底逻辑移除，强制依赖 Emissary RBAC | ⚠️ **必须处理** | 须确保 workflow ServiceAccount 已配置 `create workflowtaskresults` 权限（v3.3.6 集群应已满足，但升级时需再次核实） |
| **v3.6** | PostgreSQL 归档表列类型从 `json` 迁移到 `jsonb` | ⚠️ **视情况** | 若使用 PostgreSQL 存储归档 Workflow，controller 启动时将自动获取 ACCESS EXCLUSIVE 锁进行迁移，大数据量（10 万+条或单条 100KB+）时停机时间可能较长，需提前规划 |
| **v3.6** | `ARGO_TEMPLATE` 环境变量从 main container 移除 | ⚠️ **需确认** | 若 Pod 内业务代码读取此环境变量，需进行适配 |
| **v3.6** | Prometheus metrics TLS 默认开启 | ⚠️ **监控侧** | `/metrics` 端点默认启用 TLS，如 Prometheus 抓取配置未做 TLS 配置需更新；或设置 `metricsConfig.secure: false` 关闭 |
| **v3.6** | Prometheus 指标重命名 | ⚠️ **监控侧** | 4 个指标名称变更（见下表），需更新 Dashboard 和告警规则 |
| **v3.6** | **JSON 模板表达式返回 JSON 格式** | ⚠️ **轻微** | 之前 map/array 类型的 expression 结果以 Golang 格式输出（`map[key:value]`），现在输出标准 JSON（`{"key":"value"}`）。若 Argon builder 中有 expression 产出 map/array 且下游消费其字符串格式，行为会变化 |
| **v3.6** | **节点错误信息前缀加入容器名** | ⚠️ **轻微** | Workflow 节点错误信息格式变更（前缀容器名），若使用 `lastRetry.message` 做条件重试（`retryStrategy.expression`）或 `TRANSIENT_ERROR_PATTERN` 匹配，需更新匹配规则 |
| **v3.6** | Server `--base-href`/`ARGO_BASE_HREF` 参数名变更 | ⚠️ **部署侧** | 旧参数 `--basehref`/`ARGO_BASEHREF`/`BASE_HREF`/`ALLOWED_LINK_PROTOCOL` 已移除，需更新 argo-server 部署配置 |

**v3.6 Prometheus 指标重命名对照表**：

| 旧名称 | 新名称 |
|---|---|
| `argo_workflows_count` | `argo_workflows_gauge` |
| `argo_workflows_pods_count` | `argo_workflows_pods_gauge` |
| `argo_workflows_queue_depth_count` | `argo_workflows_queue_depth_gauge` |
| `log_messages` | `argo_workflows_log_messages` |

---

## 四、Argon 依赖栈安全性确认

```
github.com/argoproj/argo-workflows/v3  v3.1.3
k8s.io/api                              v0.19.7   ← 远低于有问题的 0.35.0，安全
google.golang.org/grpc                  v1.40.1   ← grpc.WithInsecure() 在 v1.46 才废弃，安全
k8s.io/client-go                        v0.19.6
```

> **说明**：GitHub 上存在一个已知兼容性问题 [#15266](https://github.com/argoproj/argo-workflows/issues/15266)：当项目同时使用 `k8s.io/api >= 0.35.0` 时，argo apiclient 无法正常工作（因 gogo/protobuf 全局注册表被移除）。Argon 使用 `k8s.io/api v0.19.7`，**完全不受此问题影响**。

---

## 五、升级前验证清单

### 必须完成（阻断性，上线前必做）

- [ ] **确认 Emissary executor 配置**：检查集群 `workflow-controller-configmap`，确保已配置 Emissary executor 并**清除** `containerRuntimeExecutors`/`containerRuntimeExecutor` 中其他 executor 的配置。v3.4 起非 Emissary executor 已全部移除，保留旧配置会导致 controller 启动失败
- [ ] **核实 ServiceAccount RBAC**：确认 workflow ServiceAccount 已配置 `create workflowtaskresults` 权限（v3.3 引入，v3.6 移除兜底逻辑后强制要求），v3.3.6 集群应已满足，但需在 v3.7 环境中再次验证
- [ ] **更新镜像拉取地址**：将 `argoproj/argoexec`、`argoproj/workflow-controller`、`argoproj/argocli` 等镜像地址全部改为 `quay.io/argoproj/` 前缀，Docker Hub 地址已停用

### 应该完成（运行时行为验证）

- [ ] **测试带 `When` 条件的 DAG 任务**：重点验证上游节点因 `when` 条件被跳过时，下游任务对其输出参数的引用是否会报终止错误，必要时为相关 `outputs.parameters` 添加 `valueFrom.default` 或为消费方输入添加 `default` 兜底
- [ ] **排查 expression 求值为 nil 的场景**：检查 `argo_workflow_builder.go` 中所有 `valueFrom.expression` 用法，确认 map 取值、`find()` 查找等操作存在兜底逻辑（`valueFrom.default` 或 `??` 表达式兜底）
- [ ] **核查 JSON 模板表达式输出格式**：若 builder 中存在 expression 产出 map/array 并被下游以字符串形式消费，需验证 JSON 格式变更是否导致解析异常
- [ ] **全链路 Workflow 操作验证**：Create → Get → List → Suspend → Resume → Retry → Terminate → Delete
- [ ] **流式接口验证**：WatchEvents、WorkflowLogs
- [ ] **Artifact 相关验证**：S3 Artifact 输入输出（含 ListBucket 权限确认）、HTTP Artifact 输入（v3.3 起无 scheme 默认 https，现有集群已生效）
- [ ] **PodSpecPatch 验证**：Job 运行时 resources 覆盖功能（依赖 Emissary RBAC）
- [ ] **CronWorkflow 验证**：创建、调度触发、挂起/恢复

### 需评估（依环境而定）

- [ ] **PostgreSQL 归档表迁移**：若使用 PostgreSQL 存储归档 Workflow，评估数据量决定是否需要提前手动迁移（json → jsonb），避免升级时长时间持有 ACCESS EXCLUSIVE 锁阻塞读写
- [ ] **Prometheus 指标更新**：依据第三节重命名对照表更新 Grafana Dashboard 和告警规则；检查自定义指标名称中是否含 `.` 或 `-` 字符
- [ ] **argo-server 部署配置**：更新 `--base-href`/`ARGO_BASE_HREF` 参数名，移除已废弃的 `ALLOWED_LINK_PROTOCOL`/`BASE_HREF` 环境变量
- [ ] **Metrics TLS 配置**：确认 Prometheus 抓取配置支持 TLS，或在 `metricsConfig` 中设置 `secure: false`

### 可选（平滑迁移建议）

- [ ] **SDK 版本升级至 v3.7.x**：模块路径不变，升级成本低，可解锁新的过滤 API（按时间戳过滤 Workflow 列表），且与服务端版本保持一致有助于问题排查

---

## 六、参考资料

- [Argo Workflows 升级指南（含 v3.4～v3.7 全部 Breaking Changes）](https://argo-workflows.readthedocs.io/en/release-3.7/upgrading/)
- [Argo Workflows v3.7.0 Release Notes](https://github.com/argoproj/argo-workflows/releases/tag/v3.7.0)
- [Argo Workflows 3.7 官方博客](https://blog.argoproj.io/argo-workflows-3-7-4eb9a2f0f918)
- [workflow.proto v3.7](https://github.com/argoproj/argo-workflows/blob/release-3.7/pkg/apiclient/workflow/workflow.proto)
- [Workflow RBAC 文档](https://argo-workflows.readthedocs.io/en/release-3.7/workflow-rbac/)
- [跳过/省略节点输出参数规则说明](https://argo-workflows.readthedocs.io/en/release-3.7/outputs-skipped-omitted-nodes/)
- [apiclient 与 k8s.io/api 0.35.0 兼容性问题 #15266](https://github.com/argoproj/argo-workflows/issues/15266)
