# WorkCluster kubeconfig 配置链路说明

> 工程仓库：Argon（`server/controller/workcluster`、`server/common/util.go`、`persist/sqldb/workcluster.go`）  
> 目的：说明 `argon_work_clusters.kube_config` / `kube_config_secret` 的含义、注册链路与运行时用法。

---

## 1. 结论摘要

| 问题 | 答案 |
|------|------|
| `kube_config_secret` 是什么？ | **不是** kubeconfig 正文，而是 master 上某个 Secret 的**坐标**（JSON：`namespace` / `name` / `key`） |
| 工作集群怎么注册？ | master 上带 label `argon.imgo.tv/workcluster` 的 **ConfigMap** → DB Pending → 校验补齐凭证 → Running |
| 运行时怎么连工作集群？ | `GetWorkCluster` 读 DB → **优先用 `kube_config` 全文**；仅当其为空时才按 `kube_config_secret` 去 master 拉 Secret |
| 只建 Secret、不建 ConfigMap？ | **不够**：没有 WorkCluster 行就没有集群身份/UID |
| Running 后还要不要 ConfigMap？ | 请求路径**不读** ConfigMap；ConfigMap 是注册/更新入口 |

正常 Running 的工作集群，表里**往往同时有** `kube_config`（全文）和 `kube_config_secret`（JSON）。

---

## 2. 字段含义

表：`argon_work_clusters`

| 列 | 对应结构体字段 | 含义 |
|----|----------------|------|
| `kube_config` | `WorkCluster.KubeConfig` | kubeconfig YAML **全文** |
| `kube_config_secret` | `WorkCluster.KubeConfigSecret` | Secret **引用**的 JSON 字符串 |

```go
type KubeConfigSecret struct {
    Namespace string // Secret 所在 ns（通常为 Argon backend ns，如 argon）
    Name      string // Secret 名（自动生成时常为 workcluster-<UID>）
    Key       string // Secret.Data 的 key（自动生成时为 config）
}
```

示例：

```json
{"namespace":"argon","name":"workcluster-df268b77-a82b-4c7a-aed0-5a83ec599173","key":"config"}
```

等价于：

```bash
kubectl -n argon get secret workcluster-df268b77-a82b-4c7a-aed0-5a83ec599173 \
  -o jsonpath='{.data.config}' | base64 -d
```

与 ConfigMap `argoServers` 的分工：

- **`argoServers`**：各集群 **Argo gRPC URL**
- **WorkCluster kubeconfig**：该集群 **Kubernetes API 认证**（日志/Informer/资源同步等）

---

## 3. 配置全链路

```text
master ConfigMap (label: argon.imgo.tv/workcluster)
    │
    ▼
ClusterController 解析 data → Create/Update argon_work_clusters (phase=Pending)
    │
    ▼
WorkClusterManager 出队
    │
    ▼
validatePendingWorkCluster（二选一入参 → 补齐成一对）
    │   ├─ 只有 KubeConfig 全文 → 建/更新 master Secret → 回填 KubeConfigSecret
    │   └─ 只有 KubeConfigSecret → Get Secret → 把正文写入 KubeConfig
    │
    ▼
（可选）Admiralty 安装等；SyncNamespacesToWorkCluster
    │
    ▼
UpdateWorkCluster → phase=Running（此时两字段通常都已落库）
    │
    ▼
运行时 GetWorkClusterK8sClient / GetWorkClusterRestConfig
    └─ 优先 kube_config；否则按 kube_config_secret 读 Secret
```

### 3.1 入口：WorkCluster ConfigMap

- Watch 范围：master、`backendOpts.Namespace`、label **存在** `argon.imgo.tv/workcluster`
- 代码：`server/controller/controller.go`、`server/controller/workcluster.go`
- `data.kubeConfig`：特殊处理，整段作为全文
- 其它 `data` 键拼成 YAML 反序列化（可含多行 `kubeConfigSecret`）

### 3.2 校验：`validatePendingWorkCluster`

代码：`server/controller/workcluster/common.go`

规则：

1. `KubeConfig` 与 `KubeConfigSecret` **不能都空**
2. **不能同时指定**（注册入参二选一）
3. 校验通过后会把对象改成「**两边都有**」，再随 Running 更新写回 DB

| 注册时只给 | 校验行为 | 落库结果 |
|------------|----------|----------|
| 仅全文 `KubeConfig` | 校验 → 在 master `backendOpts.Namespace` 创建/更新 Secret `workcluster-<UID>`，key=`config` → 补写 `KubeConfigSecret` | 两字段都有 |
| 仅 `KubeConfigSecret` | 用 master client Get Secret → 校验 → 正文写入 `KubeConfig` | 两字段都有 |

### 3.3 master 例外

`initMasterWorkCluster` 创建的 master 行：`IsMaster=true`，**不依赖**上述两字段；本集群使用进程内 `kubeClientSet`。

---

## 4. 运行时：`kube_config_secret` 怎么用

建连入口：`server/common/util.go` → `getWorkClusterClientConfig`

```text
if KubeConfig != ""  →  NewClientConfigFromBytes(KubeConfig)   // 常见路径
else if KubeConfigSecret != nil
                     →  master.Secrets.Get(ns,name) → Data[key]
else                 →  error
```

要点：

1. Running 后若 `kube_config` 有值（常态）→ **不会读 Secret**
2. 仅 `kube_config` 为空时才用 `kube_config_secret` 兜底
3. `GetWorkClusterK8sClient` 按 UID 缓存在 `workClusterClientMap`

调用方示例：

- Job 日志：`getJobK8sClient` → `GetWorkClusterK8sClient`
- 多集群 Workflow Informer：`GetWorkClusterRestConfig`
- Namespace / Volume / ImageSecret 等到工作集群的同步

历史用途：Admiralty `ClusterTarget.spec.kubeconfigSecret` 嵌入同一引用，由 **Admiralty** 读 master Secret（非 Argon 每次请求必读）。

---

## 5. 操作方式

### 方式一（推荐）：ConfigMap 带 `kubeConfig`，Secret 自动生成

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: <WorkCluster.Name>          # 建议与 argoServers 的 key 一致
  namespace: argon
  labels:
    argon.imgo.tv/workcluster: ""   # 必须是 label
data:
  displayName: "..."
  clusterType: admiralty
  isMaster: "false"
  provider: "..."
  storageClass: "..."               # 必填
  needInstall: "false"              # 直投模式可 false
  kubeConfig: |
    apiVersion: v1
    kind: Config
    ...
```

不要同时写 `kubeConfigSecret`。

### 方式二：先建 Secret，ConfigMap 只写引用

```bash
kubectl -n argon create secret generic wc-xxx-kubeconfig \
  --from-file=config=/path/to/workcluster.kubeconfig
```

```yaml
data:
  # ... 其它字段同上，不要写 kubeConfig
  kubeConfigSecret: |
    namespace: argon
    name: wc-xxx-kubeconfig
    key: config
```

### 已有 Running 集群核对

```bash
# 看表里 kube_config_secret JSON，再查对应 Secret
kubectl -n argon get secret workcluster-<UID> \
  -o jsonpath='{.data.config}' | base64 -d
```

- Secret 在且 `kube_config` 有内容 → 运行时一般已可用
- 不建议直接手改 DB；改凭证应走 ConfigMap 更新或更新 Secret 内容（并理解优先读 `kube_config`）

---

## 6. 常见误解

| 误解 | 实际 |
|------|------|
| 必须手补 `kube_config` 才能连 | 否；Secret 引用路径校验后也会写入 `kube_config` |
| 运行时一定读 Secret | 否；有全文则优先 DB |
| 有 Secret 就够 | 否；还要有 WorkCluster（通常靠 ConfigMap 注册） |
| ConfigMap 参与每次请求 | 否；请求只认 DB（+必要时 Secret） |

---

## 7. 相关代码索引

| 环节 | 路径 |
|------|------|
| ConfigMap Watch / 入表 | `server/controller/workcluster.go` |
| Pending 校验与 Secret 回填 | `server/controller/workcluster/common.go` |
| Pending→Running | `server/controller/workcluster/workcluster_manager.go` |
| 运行时建连 | `server/common/util.go`（`getWorkClusterClientConfig` / `GetWorkClusterK8sClient`） |
| Job 取执行集群 client | `server/job/job_server.go`（`getJobK8sClient`） |
| 表序列化 | `persist/sqldb/workcluster.go` |
| 类型定义 | `pkg/apis/core/v1alpha1/workcluster_types.go` |
