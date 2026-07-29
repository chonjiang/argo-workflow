# 非 ConfigMap 配置使用说明

> 适用版本：**v3.7.x**  
> 本文档梳理包括 Controller/Server **环境变量**、启动参数、Namespace 级标签、Workflow spec 级字段等。

---

## 配置层级总览

Argo Workflows 的配置分散在多个层级，按生效范围从大到小：


| 层级                    | 方式                                               | 生效范围       | 动态生效                            |
| --------------------- | ------------------------------------------------ | ---------- | ------------------------------- |
| Controller / Server 级 | ConfigMap；Deployment `env` / `args`              | 全集群        | ConfigMap 大部分是；`env`/`args` 需重启 |
| Namespace 级           | Kubernetes Namespace 标签                          | 单命名空间      | **是**                           |
| Workflow 级            | Workflow `spec`；用户自定义 ConfigMap（Semaphore、制品仓库等） | 单次提交 / 引用方 | spec 随提交；用户 ConfigMap 限额实时生效    |




## 一、Controller Deployment 环境变量

修改 `workflow-controller` / `argo-server` Deployment 的 `env`，**滚动重启后生效**。


| 变量                                         | 默认（v3.7） | 说明                                                          | 建议                                                                  |
| ------------------------------------------ | -------- | ----------------------------------------------------------- | ------------------------------------------------------------------- |
| `POD_NAMES`                                | `v2`     | 控制任务 Pod 命名规范；**controller 与 server 须同值**；仅对新创建 Workflow 生效 | 格式：`v1` = `<node-id>`；`v2` = `<workflowName>-<templateName>-<hash>` |
| `PROMETHEUS_LEGACY_NAME_VALIDATION_SCHEME` | `false`  | 自定义指标名中 `.`/`-` 是否按旧规则替换为 `_`                               | 仅当 Workflow 自定义指标含 `.`/`-` 时设 `true`                                |
| `ARGO_REMOVE_PVC_PROTECTION_FINALIZER`     | `true`   | Workflow 删 PVC 时是否主动去掉 pvc-protection                       | 一般保持 `true`；需与老集群删除时序完全一致时再设 `false`                                |
| `ARGO_EVENT_ASYNC_DISPATCH`                | 同步       | Webhook 事件是否异步派发                                            | 仅 webhook 客户端超时时考虑 `true`                                           |
| `ARGO_TRACE`                               | 关闭       | 调试追踪日志                                                      | 排查时临时开启                                                             |
| `LEADER_ELECTION_IDENTITY`                 | （官方清单已配） | 多副本选主身份                                                     | 保持官方 `fieldRef: metadata.name` 即可                                   |


```yaml
# workflow-controller / argo-server 的 containers[].env（示例）
env:
  - name: POD_NAMES
    value: "v1"    # 与现网 v3.3.6 对齐；切 v2 时两边都改
  # - name: PROMETHEUS_LEGACY_NAME_VALIDATION_SCHEME
  #   value: "true"
  # - name: ARGO_REMOVE_PVC_PROTECTION_FINALIZER
  #   value: "false"
```

---



## 二、Controller Deployment 启动参数

修改 `workflow-controller` Deployment 的 `args` 字段，**重启后生效**。

```yaml
args:
  - --configmap
  - workflow-controller-configmap    # 指定 ConfigMap 名称（默认值，一般无需改动）

  # ── 并发与性能 ────────────────────────────────────────────────────────────
  - --workflow-workers                # Workflow 协程数（默认 32，高并发场景可调大）
  - "64"
  - --burst                           # kube-apiserver 客户端突发请求上限（默认 30）
  - "50"
  - --qps                             # kube-apiserver 客户端稳定 QPS（默认 20）
  - "40"

  # ── 日志 ─────────────────────────────────────────────────────────────────
  - --log-level                       # 日志级别：debug | info | warn（默认 info）
  - "info"
  - --log-format                      # 日志格式：text | json（默认 text，json 便于接 EFK/Loki）
  - "json"

  # ── 命名空间隔离 ──────────────────────────────────────────────────────────
  # 仅监听指定命名空间（命名空间级安装时使用，集群级安装不需要）
  # - --managed-namespace
  # - "argon"
```

**常用参数说明**：


| 参数                    | 默认值   | 说明                               |
| --------------------- | ----- | -------------------------------- |
| `--workflow-workers`  | 32    | Workflow 并发处理协程数，高并发场景建议 ≥64     |
| `--qps`               | 20    | kube-apiserver 客户端稳定 QPS         |
| `--burst`             | 30    | kube-apiserver 客户端突发上限           |
| `--log-format`        | text  | `json` 格式便于 EFK/Loki 结构化采集       |
| `--log-level`         | info  | 排查问题时临时改为 `debug`                |
| `--managed-namespace` | 空（全局） | 命名空间级安装时指定，限制 Controller 只监听该 NS |


> **注意**：  
>
> 1. `--executor-image`（旧版指定 argoexec 镜像）在 v3.4+ 已被 ConfigMap `executor.image` 替代；两者共存时 CLI 优先。
> 2. `--pod-workers` **在 v3.7 已移除**（Pod informer 直写队列），勿再配置，写了也会被忽略。

---



## 三、Namespace 级配置



### 3.1 动态命名空间并行度（v3.7 新增）

给 Kubernetes **Namespace 对象**打标签，为单个命名空间设置独立的并行度上限。该值**实时生效**，Controller 持续监听变化，无需重启。

**优先级**：`Namespace 标签` > ConfigMap `namespaceParallelism` > ConfigMap `parallelism`

```bash
# 为 argon 命名空间设置独立并行度上限为 50（覆盖全局 namespaceParallelism）
kubectl label namespace argon workflows.argoproj.io/parallelism-limit=50

# 修改上限
kubectl label namespace argon workflows.argoproj.io/parallelism-limit=30 --overwrite

# 移除标签，回退到全局 namespaceParallelism
kubectl label namespace argon workflows.argoproj.io/parallelism-limit-
```

**前提条件**：Controller ServiceAccount 必须有 Namespace 的读权限，否则标签被静默忽略：

```yaml
# 追加到 workflow-controller ClusterRole
rules:
  - apiGroups: [""]
    resources: ["namespaces"]
    verbs: ["get", "watch", "list"]
```

**典型用法**：多团队共享集群时，按命名空间差异化配置并行度（如 GPU 任务命名空间限制更严，普通任务命名空间宽松）。

---



## 四、Workflow spec 级配置

在每个 Workflow 或 WorkflowTemplate 的 `spec` 中配置，**仅对当次提交生效**，优先级高于 ConfigMap `workflowDefaults`。

### 4.1 排队优先级

```yaml
spec:
  # 当 Controller 并行度触顶时，高优先级 Workflow 优先出队（默认 0，数字越大越优先）
  priority: 10
```



### 4.2 Workflow 内部并行度

```yaml
spec:
  # 限制单个 Workflow 内同时运行的节点数（与全局 parallelism 独立，取更小值）
  parallelism: 8
```



### 4.3 自动清理（TTL 策略）

```yaml
spec:
  ttlStrategy:
    secondsAfterSuccess: 3600      # 成功后 1 小时自动删除
    secondsAfterFailure: 86400     # 失败后 24 小时自动删除
    secondsAfterCompletion: 172800 # 任意结果完成后 48 小时删除（优先级低于上两项）
```



### 4.4 Pod GC（任务 Pod 回收）

覆盖 ConfigMap 中的全局 `podGCGracePeriodSeconds` / `podGCDeleteDelayDuration`，精细控制单次 Workflow 的 Pod 回收行为：

```yaml
spec:
  podGC:
    # OnPodCompletion | OnPodSuccess | OnWorkflowCompletion | OnWorkflowSuccess
    strategy: OnWorkflowSuccess
    # 仅回收命中指定标签的 Pod（不设则回收全部）
    labelSelector:
      matchLabels:
        app: my-workflow
    # 删除前等待时间（给日志采集留缓冲）
    deleteDelayDuration: 60s
```



### 4.5 并发同步（Semaphore / Mutex）

通过引用**用户自定义 ConfigMap** 的键值控制跨 Workflow 的并发上限。与 `workflow-controller-configmap` 无关，由用户自行创建和维护，锁限额修改后**实时生效**。

**Step 1 — 创建 Semaphore 限额 ConfigMap（业务命名空间）**：

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: argo-sync-config
  namespace: argon
data:
  gpu-job-limit: "4"      # 同时最多 4 个 GPU 任务
  db-migrate-limit: "1"   # 数据库迁移任务严格串行
```

**Step 2 — 在 Workflow spec 中引用**：

```yaml
spec:
  synchronization:
    semaphores:                          # v3.6+ 支持同时声明多个锁
      - configMapKeyRef:
          name: argo-sync-config
          key: gpu-job-limit
          namespace: argon              # 跨命名空间引用时显式指定

    mutexes:
      - name: db-migrate-lock           # Mutex = limit=1 的 Semaphore，无需 ConfigMap
      # 支持参数替换，实现动态命名锁（按环境/资源粒度隔离）：
      # - name: "deploy-{{workflow.parameters.env}}"
```

**Semaphore vs Mutex 选择**：


|        | Semaphore           | Mutex      |
| ------ | ------------------- | ---------- |
| 并发数    | ≥1（由 ConfigMap 值决定） | 严格 = 1     |
| 限额存储   | 用户 ConfigMap        | 无（名称即锁）    |
| 动态修改上限 | 支持（改 ConfigMap 即生效） | 不适用        |
| 适用场景   | GPU 槽位、API 调用频率限制   | 数据库迁移、单例任务 |




### 4.6 调度约束

```yaml
spec:
  # 节点选择（所有任务 Pod 继承，模板级可覆盖）
  nodeSelector:
    kubernetes.io/os: linux
    argon.imgo.tv/gpu-type: A100

  # 容忍污点
  tolerations:
    - key: "gpu"
      operator: "Exists"
      effect: "NoSchedule"

  # 亲和性（细粒度调度控制）
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
          - matchExpressions:
              - key: argon.imgo.tv/region
                operator: In
                values: ["cn-north-1"]
```



### 4.7 Pod 元数据注入

```yaml
spec:
  # 注入到所有任务 Pod 的标签和注解（模板级可追加/覆盖）
  podMetadata:
    labels:
      argon.imgo.tv/workflow-type: training
      argon.imgo.tv/team: cv
    annotations:
      # Admiralty 跨集群调度触发注解（历史用法；直投多 Argo 后不再需要）
      # multicluster.admiralty.io/elect: ""
      # multicluster.admiralty.io/use-constraints: ""
```



### 4.8 镜像拉取密钥

```yaml
spec:
  # 所有任务 Pod 继承（ConfigMap mainContainer 无法设置此字段，只能在 spec 级配置）
  imagePullSecrets:
    - name: default-registry-secret
```



### 4.9 服务账户

```yaml
spec:
  # 指定 Workflow Pod 使用的 ServiceAccount（默认使用命名空间 default SA）
  serviceAccountName: argon-argo-workflow
```



### 4.10 制品仓库引用

通过引用**用户自定义 ConfigMap** 覆盖全局制品存储配置，适合多环境/多存储场景：

```yaml
spec:
  artifactRepositoryRef:
    configMap: my-artifact-config   # 自定义制品 ConfigMap 名称
    key: s3-cn-north-1              # ConfigMap 中的键名
```

对应用户自定义制品 ConfigMap：

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: my-artifact-config
  namespace: argon
data:
  s3-cn-north-1: |
    s3:
      endpoint: s3.cn-north-1.amazonaws.com.cn
      bucket: argon-workflows
      region: cn-north-1
      accessKeySecret:
        name: s3-credentials
        key: accessKey
      secretKeySecret:
        name: s3-credentials
        key: secretKey
```

---



## 五、ServiceAccount 注解（SSO RBAC 委托）

仅在 Argo Server 使用 `--auth-mode=sso` 时生效。通过 ServiceAccount 上的注解将 OIDC 用户/组映射到 Kubernetes 权限，支持**按命名空间独立配置**访问控制：

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: argon-team-rw
  namespace: argon
  annotations:
    # RBAC 匹配规则（OIDC claims 表达式）
    # 支持字段：groups、sub、email、iss 等
    workflows.argoproj.io/rbac-rule: "'argon-developers' in groups"
    # 优先级（同一命名空间多个 SA 时数字越大越优先匹配）
    workflows.argoproj.io/rbac-rule-precedence: "10"
```

需同时配置对应的 Role / RoleBinding 赋予该 SA 实际权限：

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: argon-team-rw-binding
  namespace: argon
subjects:
  - kind: ServiceAccount
    name: argon-team-rw
    namespace: argon
roleRef:
  kind: ClusterRole
  name: argo-role           # 或自定义 Role
  apiGroup: rbac.authorization.k8s.io
```

---



## 六、配置机制速查汇总


| 配置机制                                | 配置位置                         | 生效范围        | 动态生效   | 典型用途                     |
| ----------------------------------- | ---------------------------- | ----------- | ------ | ------------------------ |
| `workflow-controller-configmap`     | ConfigMap                    | 全集群         | 大部分是   | 系统级全局行为                  |
| `POD_NAMES` **等 env**               | Deployment `env`             | 全集群         | 否（需重启） | **Pod 命名对齐、PVC/指标等行为开关** |
| `--workflow-workers`                | Deployment args              | 全集群         | 否（需重启） | 高并发性能调优                  |
| `--log-format json`                 | Deployment args              | 全集群         | 否（需重启） | 结构化日志接入                  |
| `--managed-namespace`               | Deployment args              | 全集群         | 否（需重启） | 命名空间级安装隔离                |
| Namespace 标签 `parallelism-limit`    | `kubectl label namespace`    | 单命名空间       | **是**  | 多租户并行度差异化                |
| `spec.priority`                     | Workflow spec                | 单次提交        | —      | 紧急任务插队                   |
| `spec.parallelism`                  | Workflow spec                | 单次提交        | —      | 控制单 Workflow 内并行         |
| `spec.ttlStrategy`                  | Workflow spec                | 单次提交        | —      | 单次任务自动清理                 |
| `spec.podGC`                        | Workflow spec                | 单次提交        | —      | 精细控制 Pod 回收              |
| `spec.synchronization`              | Workflow spec + 用户 ConfigMap | 跨 Workflow  | 限额实时生效 | 资源并发保护                   |
| `spec.podMetadata`                  | Workflow spec                | 单次提交所有 Pod  | —      | 标签注入、调度注解                |
| `spec.nodeSelector` / `tolerations` | Workflow spec                | 单次提交所有 Pod  | —      | 调度约束                     |
| `spec.imagePullSecrets`             | Workflow spec                | 单次提交所有 Pod  | —      | 私有仓库拉取                   |
| `spec.serviceAccountName`           | Workflow spec                | 单次提交        | —      | 指定执行权限 SA                |
| `artifactRepositoryRef`             | Workflow spec + 用户 ConfigMap | 单次提交        | —      | 按需切换制品存储                 |
| ServiceAccount 注解 `rbac-rule`       | ServiceAccount               | 命名空间 SSO 用户 | 是      | SSO RBAC 权限映射            |


