# Namespace 资源同步独立组件方案设计

> 选型见 `output/output-16-Namespace资源同步独立组件方案选型.md`。  
> 本组件与 Argon **解耦部署**；以主集群 K8s 为权威源，将已打标 Namespace 下的约定资源镜像到开启同步的工作集群。

---

## 1. 目标

保证 Argo 工作流任务 Pod 在目标工作集群执行时，所需 Namespace 配置与主集群一致（含运维直接改主集群的情况）。

| 原则 | 说明 |
|------|------|
| 权威源 | 主集群 K8s |
| 选 ns | 仅同步打了指定 label 的 Namespace |
| 选集群 | ConfigMap 控制目标集群、资源粒度与每集群同步策略 |
| 机制 | Watch 实时同步 + 定时全量对账 |

---

## 2. 总体架构

```mermaid
flowchart LR
    CM["ConfigMap<br/>开关 / 粒度"] --> Sync["Sync Controller<br/>主集群 Deployment"]
    Sec["Secret<br/>各工作集群 kubeconfig"] --> Sync
    Master["主集群<br/>labeled Namespace"] -->|"Watch / List"| Sync
    Sync -->|"Apply"| WC1["工作集群 1"]
    Sync -->|"Apply"| WC2["工作集群 2"]
```

- 部署在**主集群**；访问主集群用 in-cluster SA。  
- 工作集群凭据：主集群 Secret（见 §3）。  
- 不读 Argon DB；Argon 只负责创建 backend ns 并打同步 label（或由运维打标）。

---

## 3. 工作集群 kubeconfig 管理

**一集群一个 Secret**，放在固定 Namespace（如 `argon-sync`），用 label 发现，变更后热更新，无需重启组件。

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: cluster-wc-01
  namespace: argon-sync
  labels:
    sync.argon.io/kubeconfig: "true"
    sync.argon.io/cluster-id: "wc-01"   # 与 ConfigMap 中 clusters 的 key 对应
type: Opaque
data:
  kubeconfig: <base64>
```

| 约定 | 说明 |
|------|------|
| 发现 | List/Watch `sync.argon.io/kubeconfig=true` |
| 主键 | `sync.argon.io/cluster-id` ↔ ConfigMap `clusters.<id>` |
| 主集群 | 不建 kubeconfig Secret，用组件 SA |
| 与 Argon | 可复用/同步写入 Argon 已有 `KubeConfigSecret` 指向的 Secret，并补齐上述 label；组件本身不依赖 Argon API |

---

## 4. Namespace 选择

在**主集群**的 Argon 工作 Namespace（backend ns）上打标，只有带标的才同步：

```yaml
metadata:
  labels:
    sync.argon.io/enabled: "true"
```

| 行为 | 说明 |
|------|------|
| 打上 label | 纳入同步：保证各**已开启**的目标集群存在同名 Namespace，并镜像四类资源 |
| 去掉 label | 停止对该 ns 的同步；**不自动删除**目标集群已有资源（避免误伤） |

目标集群侧同名 Namespace 若不存在则创建；不要求目标侧预先打标。

---

## 5. 同步资源范围（四类）

仅同步工作流任务 Pod 常用的配置类资源（主集群 → 目标集群同名 Namespace）：

| 类别 | 资源 | 说明 |
|------|------|------|
| 1 | ServiceAccount | 如 `argon-argo-workflow` |
| 2 | Role、RoleBinding | 含 `workflowtaskresults` 等权限 |
| 3 | Secret | ImagePull、S3 凭证等 |
| 4 | PersistentVolumeClaim | 只对齐 Spec；**不复制卷数据** |

不同步：Deployment/Pod/Workflow 等业务负载，以及其它未列入的类型。

Apply 时去掉 `uid` / `resourceVersion` / `ownerReferences` 等集群字段；可打 `sync.argon.io/mirrored=true` 标识由本组件写入。

---

## 6. ConfigMap：开关、粒度与同步策略

组件只读一份 ConfigMap（如 `argon-sync`/`sync-controller`）：

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: sync-controller
  namespace: argon-sync
data:
  config.yaml: |
    # 总开关
    enabled: true
    # 主集群待同步 Namespace 的 label
    namespaceSelector: "sync.argon.io/enabled=true"
    # 对账周期
    resyncPeriod: 10m
    # 默认同步策略；集群未单独指定 policy 时沿用
    defaultPolicy: CreateAndUpdate
    # 资源粒度（四类独立开关）
    resources:
      serviceAccounts: true
      roles: true          # Role + RoleBinding
      secrets: true
      pvcs: true
    # 目标集群；key = Secret 上的 cluster-id
    clusters:
      wc-01:
        enabled: true
        policy: CreateAndUpdate   # 可省略，省略则用 defaultPolicy
      wc-02:
        enabled: true
        policy: Create            # 只补齐缺失，不覆盖已有
      wc-03:
        enabled: false
```

### 6.1 同步策略 `policy`

每个目标集群一个字段即可，枚举三档，语义固定、互不叠加：

| 值 | 目标侧不存在 | 目标侧已存在 | 主侧已删除 |
|----|--------------|--------------|------------|
| `Create` | 创建 | **跳过**（不更新） | 不删除 |
| `CreateAndUpdate` | 创建 | **按主侧更新** | 不删除 |
| `Mirror` | 创建 | **按主侧更新** | **删除**目标侧同名且带 `mirrored` 标记的对象 |

说明：

- 推荐默认：`CreateAndUpdate`（主从内容对齐，又不会因主侧误删误清从侧）。  
- `Create`：适合从侧可能有人工定制、只想补齐缺失资源的集群。  
- `Mirror`：要求从侧与主侧严格一致（含删除）时使用；无 `mirrored` 标记的对象仍不删，避免误伤手工资源。  
- 解析规则：`clusters.<id>.policy` > `defaultPolicy` > 内置默认 `CreateAndUpdate`。非法值启动/热加载时报错并跳过该集群。

### 6.2 其它配置项

| 配置 | 作用 |
|------|------|
| `enabled` | 关闭后组件空转，不向任何集群写入 |
| `clusters.<id>.enabled` | 关闭后跳过该目标集群 |
| `clusters.<id>.policy` | 该集群覆盖策略（见上） |
| `defaultPolicy` | 未单独配置 `policy` 的集群使用 |
| `resources.*` | 关闭后该类资源不 Watch、不对账、不写入 |
| `namespaceSelector` | 与主集群 Namespace label 一致 |
| `resyncPeriod` | 全量对账间隔 |

缺少对应 kubeconfig Secret 的 `cluster-id`：打日志跳过，不影响其它集群。

---

## 7. 同步与对账逻辑

保持两条路径即可，不做复杂编排：

```mermaid
flowchart TD
    Start["启动 / Config 变更"] --> Load["加载 ConfigMap + kubeconfig Secret"]
    Load --> Watch["Watch 主集群：labeled ns 下四类资源"]
    Watch --> Filter{"目标集群 enabled<br/>且资源类型 enabled?"}
    Filter -->|否| Skip[跳过]
    Filter -->|是| Policy{"按该集群 policy"}
    Policy -->|Create| C["不存在则创建，存在则跳过"]
    Policy -->|CreateAndUpdate| CU["创建或按主侧更新"]
    Policy -->|Mirror| M["创建或更新；主删则删从侧 mirrored"]
    Timer["定时 resync"] --> Full["List 主侧 labeled ns + 四类资源"]
    Full --> Filter
```

**实时**：Informer 感知主侧变更 → 按开关过滤 → **按该集群 `policy` 写入**。  
**对账**：每 `resyncPeriod` 全量 List 一次，仍按各集群 `policy` 执行（`Create` 只补缺失，`CreateAndUpdate`/`Mirror` 校正内容漂移）。  
**失败**：单对象 / 单集群失败记日志并继续，不中断整轮。  
**Namespace 去标**：停止同步；不按 `policy` 级联清理目标侧资源。

kubeconfig Secret 或 ConfigMap 变更：重新加载 client / 开关 / 策略即可。

---

## 8. 权限与部署

| 项 | 要求 |
|----|------|
| 主集群 SA | 读 labeled Namespace；读写（或按粒度）四类资源；读 `argon-sync` 下 ConfigMap/Secret |
| 工作集群 | kubeconfig 对应身份需能在目标 ns 创建/更新/删除上述四类资源及 Namespace |
| 部署 | Deployment × 1（可加 leader-election，集群少时单副本亦可） |
| 观测 | 结构化日志：`cluster-id`、namespace、GVK、name、结果；可选失败计数 metrics |

---

## 9. 与 Argon / 路由改造的关系

| 组件 | 职责 |
|------|------|
| Argon | 业务；创建 backend ns 时打上 `sync.argon.io/enabled=true`；注册集群时可维护同步用 kubeconfig Secret |
| Sync Controller | 主→从配置镜像与对账 |
| `docs/08` 路由 | Workflow 投到哪一集群 |

落地注意：关闭或下线 Argon 内基于 DB 的跨集群资源扇出，避免与本组件双写。直投某工作集群前，将该集群在 ConfigMap 中 `enabled: true`，并确认相关 ns 已打标且完成至少一轮同步。

---

## 10. 验收

| 场景 | 期望 |
|------|------|
| ns 打上同步 label | 各 enabled 目标集群出现同名 ns 及已开启的四类资源 |
| 主集群改 Secret / Role | `CreateAndUpdate`/`Mirror` 集群内容对齐；`Create` 集群已有对象保持不变 |
| `policy: Create` 且目标已有同名 Secret | 跳过更新 |
| `policy: Mirror` 且主侧删除 mirrored 对象 | 目标侧同名 mirrored 对象被删除 |
| `clusters.wc-02.enabled=false` | 不再写入 wc-02；其它集群不受影响 |
| `resources.pvcs=false` | 不同步 PVC，其余三类照常 |
| 总开关 `enabled=false` | 无任何写入 |
| 目标侧误删 SA（`CreateAndUpdate`） | 对账周期内补齐 |
| 去掉 ns 同步 label | 停止同步；目标侧已有资源保留 |

---

## 11. 结论

独立 Sync Controller：**Secret 管 kubeconfig**、**主集群 Namespace label 选范围**、**只镜像四类工作流依赖资源**、**ConfigMap 控制总开关 / 集群开关 / 资源粒度 / 每集群 `policy`**。策略仅三档（`Create` / `CreateAndUpdate` / `Mirror`），Watch + 定时对账即可，不引入 CRD 与多集群平台。
