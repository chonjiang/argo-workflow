# Namespace 资源同步组件工程化落地实现

> 设计依据：[`docs/09-Namespace资源同步独立组件方案设计.md`](09-Namespace资源同步独立组件方案设计.md)。  
> 工程形态：**单独建仓的小型组件项目**（独立 Go module、独立二进制、独立 Deployment、独立发版），与 Argon 仓库解耦。  
> 目标：以主集群 K8s 为权威源，将已打标 Namespace 下的四类资源按策略镜像到工作集群；够用即可，不引入 CRD / 多集群平台。

多集群 Argo 路由在 **Argon 仓库**内改造，实现见 [`docs/11-多集群Argo路由改造工程化落地实现.md`](11-多集群Argo路由改造工程化落地实现.md)。两端仅通过 Namespace label、kubeconfig Secret 与运维约定协作，**无代码依赖、无 API 依赖**。

---

## 1. 目标与边界

| 项 | 说明 |
|----|------|
| 做什么 | Watch 主集群 labeled ns → 按 ConfigMap 开关与 policy Apply 到工作集群 |
| 权威源 | 主集群 K8s（含运维直改） |
| 不做 | 读 Argon DB；同步 Deployment/Workflow 等负载；PVC 数据面复制；与 Argon 同仓耦合 |

```mermaid
flowchart LR
    CM["ConfigMap"] --> Sync["ns-sync Controller"]
    Sec["kubeconfig Secret"] --> Sync
    Master["主集群 labeled ns"] -->|"Watch / List"| Sync
    Sync -->|"Apply"| WC["工作集群"]
```

---

## 2. 阶段划分

| 阶段 | 内容 | 产出 |
|------|------|------|
| **P0** | 建仓、二进制骨架、ConfigMap/Secret 加载、四类资源 Apply + policy、定时对账 | 可对单个目标集群同步 |
| **P1** | 多目标集群、热加载配置、RBAC/Manifest、镜像构建与发布 | 可灰度多集群 |
| **P2** | 与平台协作：主集群 ns 打标、kubeconfig Secret 规范化；确认后关闭 Argon 内 DB 扇出 | 避免双写，生产可用 |

---

## 3. 单独建仓与目录

**单独新建一个小型仓库**（示例名：`argon-ns-sync` / `ns-sync`），定位为仅做 Namespace 配置同步的控制器，不引入 Argon 业务包。

建议目录（保持精简）：

```text
argon-ns-sync/                 # 独立 Git 仓库
  go.mod                       # 独立 module，例如 git.imgo.tv/.../argon-ns-sync
  cmd/nssync/main.go           # 入口
  pkg/
    config/                    # ConfigMap 解析与热加载
    cluster/                   # Watch kubeconfig Secret → client
    sync/                      # Informer、Apply、policy、定时对账
    labels/                    # 标签常量
  manifests/                   # Deployment、RBAC、ConfigMap 样例
  Dockerfile
  Makefile / README.md
```

| 约定 | 说明 |
|------|------|
| 依赖 | 仅用 client-go 等 K8s 生态库；**不** import Argon 业务代码 |
| 发版 | 独立镜像 tag / 独立 CI；与 Argon 发版节奏无关 |
| 部署 | 主集群独立 Deployment（Namespace 建议 `argon-sync`） |
| 配置 | 仅通过本组件 ConfigMap + kubeconfig Secret，不读 Argon ConfigMap/DB |

---

## 4. 标签与 kubeconfig

### 4.1 标签常量

| Key | 值 | 用途 |
|-----|-----|------|
| `sync.argon.io/enabled` | `true` | 主集群 Namespace 纳入同步 |
| `sync.argon.io/kubeconfig` | `true` | 发现工作集群 kubeconfig Secret |
| `sync.argon.io/cluster-id` | 如 `wc-01` | 与 ConfigMap `clusters` 的 key 一致 |
| `sync.argon.io/mirrored` | `true` | 本组件写入；Mirror 删除时只删带此标对象 |

### 4.2 kubeconfig Secret

- 存放 Namespace：`argon-sync`（可配置）  
- 一集群一 Secret，`data.kubeconfig`  
- List + Watch；变更后热更新该 `cluster-id` 的 client  
- 主集群：组件 in-cluster SA，不建 Secret  

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: cluster-wc-01
  namespace: argon-sync
  labels:
    sync.argon.io/kubeconfig: "true"
    sync.argon.io/cluster-id: "wc-01"
type: Opaque
data:
  kubeconfig: <base64>
```

**命名建议：** `cluster-id` 与 Argon `argoServers` 的 key 统一为 WorkCluster.Name，便于运维对照。

---

## 5. ConfigMap 与 policy

配置仅属于本仓库 manifests / 运行时 ConfigMap，与设计文档一致：

```go
type Config struct {
    Enabled           bool
    NamespaceSelector string
    ResyncPeriod      time.Duration
    DefaultPolicy     SyncPolicy
    Resources         ResourceToggles
    Clusters          map[string]ClusterConfig
}

type ClusterConfig struct {
    Enabled bool
    Policy  SyncPolicy // 空则用 DefaultPolicy
}

// Create | CreateAndUpdate | Mirror
type SyncPolicy string
```

| policy | 不存在 | 已存在 | 主侧删除 |
|--------|--------|--------|----------|
| `Create` | 创建 | 跳过 | 不删 |
| `CreateAndUpdate` | 创建 | 按主侧更新 | 不删 |
| `Mirror` | 创建 | 按主侧更新 | 删从侧 **mirrored** 对象 |

解析：`clusters.<id>.policy` > `defaultPolicy` > `CreateAndUpdate`。非法值跳过该集群并打日志。

**写入过滤：** 总 `enabled` ∧ 集群 `enabled` ∧ 有 client ∧ 资源类型开关 → 再按 policy。

ConfigMap Watch 热加载，不必重启 Pod。

---

## 6. 四类资源与 Apply

| Toggle | 资源 | 注意 |
|--------|------|------|
| `serviceAccounts` | ServiceAccount | 必要字段拷贝 |
| `roles` | Role、RoleBinding | Binding 主体名不变 |
| `secrets` | Secret | `type` + `data`；去掉 uid/rv/ownerRefs |
| `pvcs` | PVC | 只同步 Spec；Update 失败只打日志 |

写入对象打 `sync.argon.io/mirrored=true`。目标 ns 不存在则先创建同名 Namespace。

```text
Apply(cluster, obj):
  dst = Get(...)
  if 不存在 → Create(打 mirrored); return
  policy == Create → return
  CreateAndUpdate / Mirror → Update(保留 resourceVersion)

OnSourceDeleted: 仅 Mirror 且 dst 带 mirrored → Delete
```

对账：每 `resyncPeriod` List 主侧匹配 ns → 对各 enabled 集群执行同一套 Apply。

---

## 7. RBAC 与部署

| 侧 | 权限 |
|----|------|
| 主集群 SA | get/list/watch Namespaces 与四类资源；读 `argon-sync` 下 ConfigMap/Secret |
| 工作集群 | kubeconfig 身份可 create/update/delete Namespace 与四类资源 |

部署：主集群 Deployment（单副本即可；可选 leader-election）。  
日志：`cluster-id`、namespace、GVK、name、结果。

---

## 8. 与 Argon / 平台的协作（非本仓库核心，但上线需要）

本组件不依赖 Argon API。上线时由平台或运维保证：

| 项 | 说明 |
|----|------|
| 主集群 ns 打标 | backend ns 带 `sync.argon.io/enabled=true`（可由 Argon 创建 ns 时写入，或批处理补标） |
| kubeconfig Secret | 各工作集群 Secret 带齐 label；可与 Argon `KubeConfigSecret` 同源并补标 |
| 关闭 Argon DB 扇出 | 本组件验证通过后，关闭 Argon 内 `SyncNamespaceResourcesToWorkCluster` 及 Manager 向工作集群的扇出，避免双写 |

直投联调顺序：本组件对齐资源 → Argon 配置 `argoServers` 并提交任务（见 docs/11）。

---

## 9. 开发任务拆分

| ID | 任务 | 说明 |
|----|------|------|
| S1 | 单独建仓 + `cmd/nssync` 骨架 + Dockerfile/CI | 空仓库可编译镜像 |
| S2 | ConfigMap 解析与热加载 | `pkg/config` |
| S3 | kubeconfig Secret Watch | `pkg/cluster` |
| S4 | Informer + Apply + policy | `pkg/sync` |
| S5 | 定时对账 | 同上 |
| S6 | manifests（Deployment/RBAC/ConfigMap 样例） | `manifests/` |
| S7 | 多集群开关联调 | 测试 |
| S8 | 推动平台打标 / Secret 规范 / 关闭 Argon 扇出 | 跨项目协作，不改本仓依赖 Argon |

---

## 10. 验收

| 场景 | 期望 |
|------|------|
| ns 打 `enabled=true` | enabled 目标集群出现同名 ns 与已开类型资源 |
| 主改 Secret | CreateAndUpdate/Mirror 对齐；Create 不覆盖已有 |
| `policy: Create` 且目标已有对象 | 跳过更新 |
| `policy: Mirror` 且主删 mirrored | 从侧删除 |
| `clusters.x.enabled=false` | 不写入 x |
| `resources.pvcs=false` | 不同步 PVC |
| 总开关 `enabled=false` | 无写入 |
| 去 ns 同步 label | 停止同步；从侧保留 |
| kubeconfig Secret 变更 | client 热更新 |
| 独立发版 | 不依赖 Argon 发版即可升级本组件 |

---

## 11. 风险与约定

| 项 | 约定 |
|----|------|
| PVC | 只同步 Spec |
| 去标 / 关集群 | 不自动清理从侧 |
| 双写 | 与 Argon 扇出并存期尽量短，正式切流前关闭扇出 |
| 范围 | 仅四类配置资源 |
| 仓边界 | 本仓不引用 Argon；协作只靠 K8s 标签与 Secret |

---

## 12. 结论

**单独建仓**交付小型组件 **ns-sync**：Secret 管理 kubeconfig、主集群 Namespace label 选范围、四类资源 + 三档 policy、ConfigMap 控制开关与粒度；Watch + 定时对账即可。与 Argon 路由改造分仓、分发版，仅通过标签与 Secret 约定协作。
