# Argon 平台适配性测试方案（Argo Workflows 升级验证）

> **测试目标**：验证 Argo Workflows 集群升级至 v3.7 后，Argon 应用层（业务 API、Job/CronJob 编排、Builder 组装逻辑）能否正常调用底层 Argo 服务，识别需要适配调整的代码点。
>
> **测试层级说明**：本方案聚焦 **Argon 产品 API 层**（通过 Argon 自身的 gRPC/REST 接口发起测试），区别于 `test-case/` 目录下直接面向 Argo 引擎（`argo submit`）的 TC-01~TC-05 底层特性测试。两者互补：底层用例验证 Argo 引擎本身特性，本方案验证 Argon 的封装/编排/状态同步链路是否兼容。
>
> **依据文档**：`output-1-版本梳理小结.md`（版本变更）、`output-4-sdk兼容性分析.md`（SDK 兼容性结论）、`output-5-argon对argo调用依赖盘点.md`（依赖盘点）

---

## 一、测试范围界定

### 1.1 纳入范围

| 模块 | 原因 |
|---|---|
| Job 全生命周期 | 强依赖 Argo，核心业务链路 |
| CronJob 管理 | 强依赖 Argo |
| Workflow 定义与 Lint | 强依赖 Argo（Lint）+ 编译期依赖（Builder） |
| Builder 高风险特性（When/WithParam/Artifact/PodSpecPatch/RetryStrategy/PodGC/TTL/调度/Sidecar/子工作流/ExitHandler） | 编译期依赖，跨版本字段语义风险最高 |
| Job Controller 状态同步 | 依赖 Argo Workflow Informer，状态一致性关键路径 |
| 多集群调度（WorkCluster + Admiralty） | 涉及 NodeSelector/Tolerations 跨版本兼容 |

### 1.2 明确不纳入范围

| 模块 | 原因 |
|---|---|
| BuildJob / BuildWorkflow | 后端为 Tekton，与 Argo 升级无关 |
| ArgonServing | 后端为 Knative，与 Argo 升级无关 |
| WorkflowTemplate / ClusterWorkflowTemplate gRPC | Argon 代码已封装但业务层未调用（死代码），仅做冒烟确认，不做详细用例 |
| IAM / User / Quota / Workspace / Message / Monitor / 成员体系 | 不涉及 Argo 调用 |

---

## 二、测试环境与前置条件

- Argo Workflows 集群版本：**v3.7.x**（已完成升级）
- Argon SDK 版本：`v3.1.3`（不升级，验证向下兼容，结论参考 `output-4`）
- 前置检查（参考 `output-4` 第五节清单）：
  - [ ] 集群 workflow-controller 已启用 **Emissary executor**
  - [ ] Argon 使用的 ServiceAccount 已具备 `create workflowtaskresults` 权限（替代旧版 `patch pods`）
  - [ ] 集群镜像拉取地址已切换至 `quay.io/argoproj/*`
  - [ ] Argon 各类基础资源已就绪：至少 1 个 Namespace、1 个非 Master WorkCluster、S3/MinIO 对象存储可用、Pulsar 服务可用
- 测试执行方式：优先通过 Argon **API/CLI/前端**发起操作（而非直接 `argo submit`），以验证应用层适配性

---

## 三、测试用例分级与优先级

| 优先级 | 定义 | 覆盖范围 |
|---|---|---|
| **P0（阻断级）** | 不通过则视为不可上线 | Job 基础生命周期、状态同步、Lint 校验 |
| **P1（核心级）** | 覆盖高风险 Builder 特性 | When/WithParam/Artifact/PodSpecPatch/RetryStrategy/PodGC/TTL/调度/Sidecar |
| **P2（重要级）** | 覆盖 CronJob、子工作流、多集群 | CronJob 全流程、子工作流内联、Admiralty 跨集群 |
| **P3（回归级）** | 死代码/边缘接口冒烟 | WorkflowTemplate CRUD、SubmitWorkflow、WatchWorkflows |

---

## 四、测试用例清单

### 4.1 P0：Job 基础生命周期（`ArgonJobService`）

| 用例编号 | 用例名称 | 覆盖 API | 验证点 |
|---|---|---|---|
| ARG-JOB-01 | 创建普通 Job 并成功执行完成 | `CreateArgonJob` | `BuildArgoWorkflowFromJob` 组装成功、`CreateWorkflow` 调用成功、状态最终流转为 Succeeded |
| ARG-JOB-02 | 创建 Job 后查询详情（DB 视角） | `GetArgonJob` / `GetArgonJobDetail` | DB 状态与展示字段正确 |
| ARG-JOB-03 | 创建 Job 后查询后端原始 Workflow | `GetArgonJobBackend` | `GetWorkflow` 返回的 Argo Workflow 对象结构完整（spec/status 字段无缺失） |
| ARG-JOB-04 | Job 列表查询与筛选分页 | `ListArgonJobs` / `ListArgonJobStats` | 不直接依赖 Argo，验证不受升级影响 |
| ARG-JOB-05 | 暂停中的 Job 恢复执行 | `SuspendArgonJob` → `ResumeArgonJob` | `SuspendWorkflow`/`ResumeWorkflow` 调用成功，节点正确挂起/恢复 |
| ARG-JOB-06 | 运行中 Job 停止 | `StopArgonJob` | `StopWorkflow` 生效，已运行节点正常结束，未运行节点不再调度 |
| ARG-JOB-07 | 运行中 Job 强制终止 | `TerminateArgonJob` | `TerminateWorkflow` 生效，Pod 被立即终止 |
| ARG-JOB-08 | 失败 Job 重试 | `RetryArgonJob` | `RetryWorkflow` 生效，失败节点重新执行，成功节点跳过 |
| ARG-JOB-09 | Job 重新提交（含 finalizer 清理） | `ReSubmitArgonJob` | 旧 Workflow finalizer 被正确清理并删除，新 Workflow 创建成功，优先级可覆盖 |
| ARG-JOB-10 | 删除 Job（含归档清理） | `DeleteArgonJob` | Argo Workflow 被删除，DB 记录清理，MinIO 归档对象清理 |
| ARG-JOB-11 | 创建参数非法的 Job | `CreateArgonJob` | Lint 报错信息透传正确（参考历史报错 `invalid job.inputs.<> found` 场景回归） |

### 4.2 P0：状态同步与流式接口

| 用例编号 | 用例名称 | 覆盖链路 | 验证点 |
|---|---|---|---|
| ARG-SYNC-01 | Job Controller 状态同步一致性 | Workflow Informer → `SyncArgonJob` | Argo Workflow 状态变化后，DB 中 Job 状态在合理时间内同步更新 |
| ARG-SYNC-02 | Job 完成后自动归档 | Controller → MinIO | `PutJobBackendWorkflowObjectToRepository` 成功，归档内容可通过 `GetArgonJobBackend` 降级读取 |
| ARG-SYNC-03 | Job 完成后 finalizer 自动清理 | Controller → client-go Patch | Argo Workflow 对象 finalizer 被移除，不影响后续 TTL/GC 回收 |
| ARG-SYNC-04 | PubSub 事件通知 | Controller → MessageQueue | Job 完成/失败后正确发布事件 |
| ARG-SYNC-05 | 事件流式 Watch | `WatchEvents` API | 长连接稳定，断线重连后可继续接收事件 |
| ARG-SYNC-06 | Pod 日志流式获取 | `GetArgonJobPodLog`（`WorkflowLogs`） | 运行中/已结束 Job 均可正常拉取日志流，无异常中断 |

### 4.3 P0：Workflow 定义与 Lint

| 用例编号 | 用例名称 | 覆盖 API | 验证点 |
|---|---|---|---|
| ARG-WF-01 | 创建合法 Workflow 定义 | `CreateWorkflow` | `BuildArgoWorkflowFromWorkflow` + `LintWorkflow` 通过 |
| ARG-WF-02 | 创建含环路的非法 DAG | `CreateWorkflow` / `LintWorkflow` | Lint 正确拦截并返回可读错误 |
| ARG-WF-03 | 更新已有 Workflow 定义 | `UpdateWorkflow` | Lint 复核通过，版本正确更新 |
| ARG-WF-04 | 独立 Lint 接口回归 | `LintWorkflow` API | 与 v3.1.3 时期行为一致，无新增校验规则导致误报 |

### 4.4 P1：Builder 高风险特性专项

| 用例编号 | 用例名称 | 对应特性 | 验证点 |
|---|---|---|---|
| ARG-BLD-01 | DAG 节点 When 条件为真/假两种分支 | `When` 表达式 | 条件为假时节点被跳过；**重点验证**：下游节点引用被跳过节点输出参数时的行为（v3.7.15+ 变更：无默认值时应终止报错而非卡住） |
| ARG-BLD-02 | Fan-out 循环节点批量执行 | `WithParam` | 循环正确展开为多个子任务，`{{item}}` 参数正确传递，Fan-in 聚合输出正确 |
| ARG-BLD-03 | S3 存储参数节点输入输出 | S3Artifact | 通过 Job Storage 参数上传/下载制品成功 |
| ARG-BLD-04 | HTTP URL 参数节点（含/不含 scheme） | HTTPArtifact | 验证 v3.3 起无 scheme 默认 https 的行为是否影响现有 URL 参数配置 |
| ARG-BLD-05 | Job 提交时覆盖节点资源规格 | PodSpecPatch | 运行时 CPU/Memory 覆盖生效，仅 `resourceOverWritable=true` 节点生效 |
| ARG-BLD-06 | 节点失败自动重试 | RetryStrategy | Limit + RetryPolicy（Always/OnFailure/OnError）行为符合预期 |
| ARG-BLD-07 | Job 完成后 Pod 自动回收 | PodGC | 验证 4 种策略（OnPodCompletion/OnPodSuccess/OnWorkflowCompletion/OnWorkflowSuccess）在 v3.7 并行删除机制下的实际生效效果与耗时 |
| ARG-BLD-08 | Job 完成后 TTL 到期自动清理 | TTLStrategy | `SecondsAfterFailure`/`SecondsAfterSuccess` 到期后 Workflow 被清理 |
| ARG-BLD-09 | GPU 节点调度 | Tolerations（`nvidia.com/gpu`） | GPU 节点正确调度到 GPU 资源池 |
| ARG-BLD-10 | 非 Master WorkCluster 节点调度 | NodeSelector/SchedulerName | Job 指定非 Master WorkCluster 时正确路由到目标集群 |
| ARG-BLD-11 | Pulsar MessageAgent 节点 | Sidecar | 节点容器与 Pulsar Sidecar 正常通信，消息收发正确 |
| ARG-BLD-12 | Exit Handler 节点 | `Spec.OnExit` | 无论主流程成功/失败，Exit Handler 均正确触发 |
| ARG-BLD-13 | 大规模 DAG 节点性能回归 | 子工作流内联 | 引用多层嵌套子工作流时，模板 flatten 后数量膨胀场景下的提交/解析耗时 |

### 4.5 P2：CronJob 管理

| 用例编号 | 用例名称 | 覆盖 API | 验证点 |
|---|---|---|---|
| ARG-CRON-01 | 创建定时任务并等待触发 | `CreateCronJob` | `BuildArgoCronWorkflowFromCronJob` + `CreateCronWorkflow` 成功，按 cron 表达式准时触发 |
| ARG-CRON-02 | 更新定时任务 schedule | `UpdateCronJob` | `UpdateCronWorkflow` 生效，新调度规则立即生效 |
| ARG-CRON-03 | 暂停/恢复定时任务 | `SuspendCronJob` / `ResumeCronJob` | 暂停期间不触发，恢复后正常触发 |
| ARG-CRON-04 | 查询当前 Active 实例 | `GetCronJobActive` | 正确返回当前触发中的 Argo Workflow 实例 |
| ARG-CRON-05 | 删除定时任务 | `DeleteCronJob` | `DeleteCronWorkflow` 成功，不再触发新实例 |

### 4.6 P2：多集群与跨集群调度

| 用例编号 | 用例名称 | 验证点 |
|---|---|---|
| ARG-MC-01 | Job 提交至非 Master WorkCluster（同构集群） | NodeSelector/Tolerations/SchedulerName 正确注入并生效 |
| ARG-MC-02 | Job 通过 Admiralty 跨集群调度 | Workflow 级 nodeSelector + podMetadata 注解正确传递，代理 Pod 正确绑定虚拟节点，实际负载在目标集群执行（参考 `context/2-Argon定向调度的实现.md`） |

### 4.7 P3：低优先级/回归冒烟

| 用例编号 | 用例名称 | 验证点 |
|---|---|---|
| ARG-MISC-01 | WorkflowTemplate / ClusterWorkflowTemplate CRUD 冒烟 | 确认已封装接口在 v3.7 下仍可正常调用（即使当前业务未用），避免未来启用时踩坑 |
| ARG-MISC-02 | `SubmitWorkflow` / `WatchWorkflows` 接口冒烟 | 同上 |
| ARG-MISC-03 | 历史异常场景回归 | 回归 `.prompts/task/` 中记录的历史真实报错案例（如非法 `job.inputs` 场景），确认错误处理逻辑未受升级影响 |

---

## 五、按 Argon API 组的测试矩阵总览

| gRPC Service | 覆盖用例编号 | 优先级 |
|---|---|---|
| `ArgonJobService` | ARG-JOB-01~11、ARG-SYNC-01~06 | P0 |
| `WorkflowService` | ARG-WF-01~04、ARG-BLD-01~13 | P0/P1 |
| `CronJobService` | ARG-CRON-01~05 | P2 |
| `WorkClusterService`（间接） | ARG-MC-01~02 | P2 |
| WorkflowTemplate/ClusterWorkflowTemplate（backends 内部封装，无独立 gRPC Service 对外暴露业务调用） | ARG-MISC-01 | P3 |

---

## 六、测试执行建议顺序

1. **环境冒烟**：确认 Argon Server 能正常连接新版 Argo Server（gRPC 连通性，参考此前 `failed to connect this workflowRepository` 类问题排查经验，注意区分 Argo 连接失败与对象存储连接失败）
2. **P0 用例**：Job 基础生命周期 → 状态同步 → Workflow Lint
3. **P1 用例**：Builder 高风险特性逐项验证（建议优先 ARG-BLD-01 When 条件跳过场景，这是 v3.7.15+ 明确的行为变更点）
4. **P2 用例**：CronJob 全流程 → 多集群/Admiralty 调度
5. **P3 用例**：死代码接口冒烟 + 历史问题回归

---

## 七、验收标准

- 所有 P0 用例 100% 通过，无阻断性问题
- P1 用例中 ARG-BLD-01（When 跳过节点行为）必须明确结论：是否需要在 Builder 中为输出参数补充 `valueFrom.default`
- P2 用例功能可用，允许存在需后续优化的非阻断性问题（需记录并跟踪）
- P3 用例仅做记录，不作为发布阻断条件

---

## 八、与现有测试资产的关系

| 测试资产 | 层级 | 与本方案关系 |
|---|---|---|
| `test-case/TC-01~TC-05` | Argo 引擎层（直接 `argo submit`） | 验证 Argo 引擎自身特性（DAG、重试、Semaphore、故障注入等），本方案不重复覆盖，仅在结果异常时联动排查 |
| 本方案（output-6） | Argon 应用层（Argon API） | 验证 Argon 封装/编译/状态同步逻辑，是本次升级验收的主体 |
| `output-5-argon对argo调用依赖盘点.md` | 依赖分析 | 本方案用例设计的直接依据 |
