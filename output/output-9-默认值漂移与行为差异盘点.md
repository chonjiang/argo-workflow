# Argo Workflows v3.3.6 → v3.7 默认值漂移与行为差异盘点

> **背景**：在 Argon 平台升级测试中发现，同一工作流提交至 v3.3.6 与 v3.7 集群后，任务 Pod 命名格式不一致（根因：`POD_NAMES` 默认值从 v1 变为 v2）。本文系统梳理 v3.3.6 与 v3.7 之间所有**不显式配置即走不同默认行为**的差异，以及**无法通过配置回退**的强制语义变更，作为配置对齐与测试方案设计的依据。
>
> **参考集群配置**：`yaml/old-argo-deployment.yaml`、`yaml/new-argo-deployment.yaml`、`yaml/old-argo-configmap.yaml`、`yaml/new-argo-configmap.yaml`
>
> **关联文档**：《output-4-sdk兼容性分析》《output-6-argon平台测试方案》《output-8-非ConfigMap配置使用说明》

---

## 一、结论

v3.3.6 → v3.7 的差异可分为三类：

| 类别 | 特征 | 能否靠配置对齐 |
|---|---|---|
| **A. 默认值漂移** | 不显式配置时，两版本走不同默认分支（与 `POD_NAMES` 同类） | ✅ 可以 |
| **B. 部署差异** | 非版本默认变了，而是新老集群部署清单写法不同 | ✅ 可以（改部署清单） |
| **C. 强制语义变更** | 升级后代码逻辑直接改变，无开关回退 | ❌ 只能业务验证/适配 |

**当前新集群最需立即对齐的配置项**：

1. `POD_NAMES=v1`（workflow-controller + argo-server 同时设置）
2. `metricsConfig.secure: false`（workflow-controller-configmap）

---

## 二、分类 A：默认值漂移（可通过配置对齐）

这类问题与 `POD_NAMES` 最相似：**不配就走各自版本默认，显式配置后可对齐老集群行为**。

### A1. `POD_NAMES` — Pod 命名策略

| 项 | v3.3.6 | v3.7 |
|---|---|---|
| 未配置时默认 | **v1**（Pod 名 = node ID） | **v2**（`{workflowName}-{templateName}-{hash}`） |
| 源码依据 | `release-3.3/workflow/util/pod_name.go`：`default → PodNameV1` | `release-3.7/workflow/util/pod_name.go`：`default → PodNameV2` |
| Argon 影响 | — | Pod 名变长；日志/监控按 Pod 名关联的规则失效；`WorkflowLogs` 需 controller 与 server 命名策略一致 |
| 对齐方式 | 两个 Deployment 同时设置 | |

**Pod 名示例对比**：

| 版本 | 示例 |
|---|---|
| v3.3.6 (v1) | `build-from-job-0373a192-...-nnqxc-1529594843` |
| v3.7 (v2) | `build-from-job-26b7ffef-...-gjvxz-argon-48825-template-19e24d89-3357873051` |

v2 多出的 `argon-48825-template-19e24d89` 为 Argon Builder 生成的 Template 名称。

```yaml
# workflow-controller + argo-server Deployment
env:
  - name: POD_NAMES
    value: "v1"
```

> Workflow 创建时 Controller 会写入注解 `workflows.argoproj.io/pod-name-format: v1|v2`，后续日志查询、Pod 定位均依赖此注解。**仅对新创建的 Workflow 生效**。

---

### A2. `metricsConfig.secure` — Metrics 端点 TLS

| 项 | v3.3.6 | v3.7 |
|---|---|---|
| 未配置时默认 | `GetSecure(false)` → HTTP | `GetSecure(true)` → HTTPS 自签证书 |
| 源码依据 | `release-3.3/workflow/controller/controller.go` | `release-3.7/workflow/controller/controller.go` |
| Argon 影响 | Prometheus 正常抓取 | 抓取失败（TLS 握手错误） |
| 对齐方式 | ConfigMap 显式关闭 | |

```yaml
# workflow-controller-configmap
data:
  metricsConfig: |
    secure: false
```

---

### A3. `PROMETHEUS_LEGACY_NAME_VALIDATION_SCHEME` — 自定义指标命名

| 项 | v3.3.6 | v3.7 |
|---|---|---|
| 未配置时 | 此环境变量不存在 | 默认 `false`（UTF-8 校验，`.`/`-` 不再替换为 `_`） |
| Argon 影响 | — | Workflow 自定义指标名在 Prometheus 中发生变化 |
| 对齐方式 | 仅当 Workflow 使用了含 `.` 或 `-` 的自定义指标名时设置 | |

```yaml
# workflow-controller Deployment
env:
  - name: PROMETHEUS_LEGACY_NAME_VALIDATION_SCHEME
    value: "true"
```

> 此变量仅影响**自定义**指标命名规则，不能回退 v3.6 内置指标重命名（见 A6）。

---

### A4. `ARGO_REMOVE_PVC_PROTECTION_FINALIZER` — PVC 删除保护

| 项 | v3.3.6 | v3.7 |
|---|---|---|
| 未配置时默认 | `false` | `true` |
| Argon 影响 | Workflow 删除时 PVC 可能因 `pvc-protection` finalizer 等待 Pod 删完 | 主动移除 finalizer，PVC 删除更快 |
| 对齐建议 | 一般**建议保持 v3.7 新默认**；仅当需与老集群删除时序完全一致时回退 | |

```yaml
# 仅当需要与老集群行为完全一致时
env:
  - name: ARGO_REMOVE_PVC_PROTECTION_FINALIZER
    value: "false"
```

> Argon 使用 `argon-pvc` 等 PVC，建议在测试环境对比 Workflow 结束后 PVC 清理时序。

---

### A5. `ARGO_EVENT_ASYNC_DISPATCH` — Webhook 事件派发模式

| 项 | v3.3.6 | v3.7 |
|---|---|---|
| 未配置时默认 | v3.3 起默认**同步**派发 | 同步派发 |
| Argon 影响 | 两边一致 | 若 webhook 客户端超时，可改回异步 |
| 对齐方式 | 通常无需改 | |

```yaml
# argo-server Deployment（仅 webhook 超时场景）
env:
  - name: ARGO_EVENT_ASYNC_DISPATCH
    value: "true"
```

---

### A6. 内置 Prometheus 指标名称/类型（v3.6+）

| 项 | v3.3.6 | v3.7 |
|---|---|---|
| 未配置时 | 旧指标名与类型 | 4 个指标重命名 + 部分类型变更（gauge → counter） |
| Argon 影响 | — | Grafana Dashboard / 告警规则失效 |
| 对齐方式 | **无法通过单一开关完全回退**，需更新监控配置 | |

**v3.6 内置指标重命名对照表**：

| 旧名称 | 新名称 |
|---|---|
| `argo_workflows_count` | `argo_workflows_gauge` |
| `argo_workflows_pods_count` | `argo_workflows_pods_gauge` |
| `argo_workflows_queue_depth_count` | `argo_workflows_queue_depth_gauge` |
| `log_messages` | `argo_workflows_log_messages` |

**v3.7 额外指标类型变更**（无回退开关）：

- `pods_total_count`：gauge → counter（带 `_total` 后缀）
- 自定义 counter 指标：`Float64ObservableUpDownCounter` → `Float64ObservableCounter`

---

### A7. `ARGO_TRACE` — 调试追踪

| 项 | v3.3.6 文档 | v3.7 文档 |
|---|---|---|
| 默认值 | `"1"` | `""`（关闭） |
| Argon 影响 | 日志量可能偏多 | 日志更精简 |
| 对齐方式 | 一般无需对齐；排查问题时临时开启 | |

---

## 三、分类 B：部署差异（非版本默认，但新老集群实际行为不同）

这类不是"版本默认值变了"，而是**新老 Deployment / ConfigMap 写法不同**，导致实际表现差异。

### B1. argoexec 镜像指定方式

| | 老集群 (v3.3.6) | 新集群 (v3.7) |
|---|---|---|
| 方式 | `--executor-image` CLI 参数 | ConfigMap `executor.image` |
| 当前状态 | 已配置内网镜像 ✅ | 已配置内网镜像 ✅ |
| 风险 | CLI 优先级高于 ConfigMap；v3.3 仅配 ConfigMap 不设 CLI 时会回退 `quay.io` 默认地址 | v3.7 无 CLI 参数时读 ConfigMap |
| 建议 | 新集群保持 ConfigMap 方式，**不要混用两种方式** | |

### B2. 镜像仓库前缀（Docker Hub 停用，v3.7）

| | 老集群 | 新集群 |
|---|---|---|
| 未写 registry 时 | `argoproj/xxx` → Docker Hub | 同左 → **拉取失败** |
| 当前状态 | 全部使用 `hub.imgo.tv/argon/argoproj/...` ✅ | 同上 ✅ |
| 风险 | Workflow 模板中若硬编码了无 registry 前缀的镜像 | |

### B3. `mainContainer` 全局默认（ConfigMap）

| | 老集群 ConfigMap | 新集群 ConfigMap |
|---|---|---|
| `mainContainer` | 未配置 | 未配置 |
| 风险 | 若按官方 install.yaml 添加 `mainContainer.securityContext`（`readOnlyRootFilesystem` 等），所有任务 Pod 会强制非 root + 只读根文件系统，**可能与老集群行为不同** | |

> 当前两边均未配置 `mainContainer`，暂无此问题。后续补配置时须先验证所有业务镜像兼容性。

### B4. Controller 启动参数 `--pod-workers`

| | v3.3.6 | v3.7 |
|---|---|---|
| 状态 | 支持（默认 32） | **已移除**（v3.3 起 pod informer 直写队列） |
| 影响 | 老 Deployment 若写了此参数会被忽略 | 无需配置 |

---

## 四、分类 C：强制语义变更（无配置开关，升级即生效）

这类**不能靠环境变量或 ConfigMap 回退**，必须在测试环境验证 Argon 工作流。

| # | 变更 | 引入版本 | Argon 影响 | 应对 |
|---|---|---|---|---|
| C1 | **跳过/省略节点输出参数解析** | v3.7.15+ | `When` / `WithParam` 场景：无 default 时从"卡住"变"终止报错" | 测试 DAG；补 `valueFrom.default` / 输入 `default` / `??` |
| C2 | **expression 求值为 nil 时报错** | v3.7 | 以前产出 `""`，现在失败节点 | 排查 `argo_workflow_builder.go` 中 expression 用法 |
| C3 | **JSON 模板表达式输出格式** | v3.6 | map/array 从 Golang 格式变标准 JSON | 验证下游字符串解析 |
| C4 | **节点错误信息前缀加容器名** | v3.6 | `lastRetry.message` / `TRANSIENT_ERROR_PATTERN` 匹配失效 | 更新重试匹配规则 |
| C5 | **`ARGO_TEMPLATE` 从 main 容器移除** | v3.6 | Pod 内业务代码读此变量会失败 | 确认业务镜像是否依赖 |
| C6 | **参数覆盖优先级修正** | v3.7 | `value` vs `valueFrom.configMapKeyRef` 优先级反转 | 检查 WorkflowTemplate 参数配置 |
| C7 | **归档 Workflow 按 name 查询** | v3.7 | 多条重试记录时返回最新而非报错 | 验证 `GetArgonJobBackend` 降级逻辑 |
| C8 | **RBAC 兜底逻辑移除** | v3.6 | 无 `create workflowtaskresults` 权限则任务失败 | v3.3.6 应已满足，升级时再核实 |
| C9 | **List API 同时返回归档 Workflow** | v3.5 | `ListWorkflows` 结果集变大（加法变更） | 验证 Argon List 逻辑 |
| C10 | **HTTP Artifact 默认 https** | v3.3 | 无 scheme URL 走 https | 老集群已生效，两边一致 |

### C1 / C2 补充说明（Argon 高风险项）

v3.7.15+ 对跳过/省略节点输出参数的处理规则：

- 生产者声明了 `valueFrom.default` → 引用解析为默认值
- 消费者输入声明了 `default` → 输入 default 生效
- 表达式引用 → `nil`，可用 `??` 兜底
- **以上均未处理** → 节点**终止报错**（不再无限 requeue）

官方明确：**无配置开关可 opt-out**，升级即对所有 Workflow 生效。

详见：[Outputs of Skipped and Omitted Nodes](https://argo-workflows.readthedocs.io/en/release-3.7/outputs-skipped-omitted-nodes/)

---

## 五、v3.7 对齐 v3.3.6 推荐配置清单

若目标是让 v3.7 新集群在**平台层面**尽可能复现 v3.3.6 行为：

### 5.1 workflow-controller Deployment

```yaml
env:
  - name: POD_NAMES
    value: "v1"
  # 仅当 Workflow 自定义指标名含 . 或 - 时启用：
  # - name: PROMETHEUS_LEGACY_NAME_VALIDATION_SCHEME
  #   value: "true"
  # 仅当需要与老集群 PVC 删除时序完全一致时启用：
  # - name: ARGO_REMOVE_PVC_PROTECTION_FINALIZER
  #   value: "false"
```

### 5.2 argo-server Deployment

```yaml
env:
  - name: POD_NAMES
    value: "v1"
```

> **必须**与 workflow-controller 设置相同值，否则 `WorkflowLogs`、UI 日志页等按 Pod 名查找的功能会异常。

### 5.3 workflow-controller-configmap

```yaml
data:
  metricsConfig: |
    secure: false
  executor: |
    image: hub.imgo.tv/argon/argoproj/argoexec:v3.7.15
    imagePullPolicy: IfNotPresent
    resources:
      limits:
        cpu: 500m
        memory: 512Mi
  namespaceParallelism: "20"
  # 不要添加 mainContainer 安全配置，除非已验证所有业务镜像兼容
```

### 5.4 快速应用（kubectl）

```bash
# Pod 命名对齐
kubectl -n argo set env deployment/workflow-controller POD_NAMES=v1
kubectl -n argo set env deployment/argo-server POD_NAMES=v1

# 等待滚动更新
kubectl -n argo rollout status deployment/workflow-controller
kubectl -n argo rollout status deployment/argo-server
```

Metrics TLS 需通过 ConfigMap patch 或 YAML apply 设置 `metricsConfig.secure: false`。

---

## 六、验证方法

### 6.1 配置生效检查

```bash
# 确认 POD_NAMES 已注入
kubectl -n argo get deploy workflow-controller -o jsonpath='{.spec.template.spec.containers[0].env}' | jq .
kubectl -n argo get deploy argo-server -o jsonpath='{.spec.template.spec.containers[0].env}' | jq .

# 确认新 Workflow 的 pod-name-format 注解
kubectl get wf <workflow-name> -n <namespace> \
  -o jsonpath='{.metadata.annotations.workflows\.argoproj\.io/pod-name-format}'
# 预期：v1
```

### 6.2 行为验证

| 验证项 | 方法 | 预期 |
|---|---|---|
| Pod 命名 | 提交 Job，检查 Pod 名 | 不含 template 名称段 |
| 日志接口 | Argon `GetArgonJobPodLog` | 正常拉取 |
| Metrics 抓取 | Prometheus scrape controller:9090/metrics | HTTP 200 |
| When 条件 DAG | 测试用例 ARG-BLD-01 | 明确跳过节点行为结论 |

---

## 七、优先级汇总

| 优先级 | 项目 | 类别 | 当前新集群状态 |
|---|---|---|---|
| **P0** | `POD_NAMES` v1/v2 | A | ❌ 未配置，已观察到 Pod 名差异 |
| **P0** | 跳过节点输出 / expression nil | C | 需测试验证 |
| **P1** | `metricsConfig.secure` | A | ❌ 未配置，Prometheus 可能抓不到 |
| **P1** | RBAC `workflowtaskresults` | C | 老集群应已满足，需再核实 |
| **P1** | 内置指标重命名/类型变更 | A+C | 监控侧需更新 |
| **P2** | `PROMETHEUS_LEGACY_NAME_VALIDATION_SCHEME` | A | 视自定义指标使用情况 |
| **P2** | JSON 表达式格式 / 错误信息前缀 | C | 视 Workflow 模板复杂度 |
| **P2** | `ARGO_TEMPLATE` 移除 | C | 视业务镜像是否依赖 |
| **P3** | `ARGO_REMOVE_PVC_PROTECTION_FINALIZER` | A | 建议保持 v3.7 新默认 |
| **P3** | `ARGO_EVENT_ASYNC_DISPATCH` | A | 两边默认一致，通常无需改 |

---

## 八、参考资料

- [Argo Workflows 升级指南（v3.3～v3.7）](https://argo-workflows.readthedocs.io/en/release-3.7/upgrading/)
- [Environment Variables（v3.7）](https://argo-workflows.readthedocs.io/en/release-3.7/environment-variables/)
- [Outputs of Skipped and Omitted Nodes](https://argo-workflows.readthedocs.io/en/release-3.7/outputs-skipped-omitted-nodes/)
- [pod_name.go v3.3](https://github.com/argoproj/argo-workflows/blob/release-3.3/workflow/util/pod_name.go)
- [pod_name.go v3.7](https://github.com/argoproj/argo-workflows/blob/release-3.7/workflow/util/pod_name.go)
- [POD_NAMES v2 as Default #7279](https://github.com/argoproj/argo-workflows/issues/7279)
- [Use Pod Names v2 by default #8748](https://github.com/argoproj/argo-workflows/pull/8748)
