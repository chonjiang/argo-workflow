# 工作集群 Namespace 资源同步改造方案设计

> 配套 `docs/08`：路由决定 Workflow 投到哪一集群；本方案保证各工作集群上 backend Namespace 及依赖配置与**主集群**对齐。

---

## 1. 问题与目标

### 现状问题

现有多集群扇出（`SyncNamespaceResourcesToWorkCluster` 等）以 **Argon DB 为源**，在目标集群按 DB 字段重建 Secret / PVC。

因此：运维若直接在**主集群**改清单（Secret、RBAC、PVC 规格等），未走 Argon API → DB 不变 → 工作集群不会跟着变；若再按 DB 巡检，反而会把从集群「纠」回 DB，与主集群继续漂移。

### 目标

以**主集群 K8s 实际配置为权威源**，将各 backend Namespace 下的约定资源**镜像**到全部 Running 工作集群，做到主从配置一致（与是否经过 Argon API 无关）。

```mermaid
flowchart LR
    Master["主集群 K8s<br/>backend Namespace"] -->|"List / Get"| Sync["同步逻辑"]
    Sync -->|"Apply / 对齐"| WC1["工作集群 1"]
    Sync -->|"Apply / 对齐"| WC2["工作集群 2"]
```

DB 仍用于平台元数据与生命周期；**跨集群配置对齐不再读 DB 拼装内容**。

---

## 2. 同步范围

以主集群上每个 Argon backend Namespace（如 `argon-{uid}`）为单元，镜像下列资源到工作集群**同名 Namespace**：

| 资源 | 对齐方式 |
|------|----------|
| Namespace | 主有从无则创建 |
| ServiceAccount / Role / RoleBinding | 按主集群对象镜像（含运维手工改动） |
| Secret | 镜像 `data` / `type`（ImagePull、S3 凭证等） |
| PVC | 仅对齐 Spec（容量、StorageClass、AccessModes 等）；**不搬迁卷内数据** |

不在本期做：CRD/Controller 配置、非 backend ns 资源、PVC 数据面复制。

Namespace 清单来源：主集群上带 Argon 管理标识的 backend ns（推荐用既有 label/命名规则识别）；也可用 DB Ready Namespace 的 `Backend` 字段限定范围，但**资源内容一律从主集群 Get**。

---

## 3. 核心改造

抛弃「按 DB 重建」作为对账手段，改为「主集群 → 工作集群」镜像。

### 3.1 同步核心（新建，替代 DB 拼装对账）

对每个 `(backendNs, workCluster)`：

1. 确保工作集群存在同名 Namespace  
2. 从主集群 List：SA、Role、RoleBinding、Secret、PVC  
3. 对每个对象：去掉集群无关元数据后，在工作集群 CreateOrUpdate（内容与主侧一致）  
4. （可选、宜谨慎）从侧多出且带同步标记的对象可删除，避免脏资源；首期可不做删除，只做「主有从齐」

复用现有 `GetWorkClusterK8sClient` 拿主/从 client；**不再**在对账路径调用 `syncImageSecretsToWorkCluster` / `syncVolumesToWorkCluster` / `syncStoragesToWorkCluster` 这类按 DB 写从集群的逻辑。

写路径扇出（Manager 里 Create/Delete）可暂时保留作「尽快触达」，最终一致性以主从镜像为准；后续可逐步弱化 DB 扇出，避免双写打架。

### 3.2 触发方式

| 触发 | 行为 |
|------|------|
| 定时巡检（如 10min） | 全量：主集群各 backend ns → 全部 Running 工作集群 |
| WorkCluster → Running | 对该集群做一轮全量镜像 |
| （可选）Watch 主集群 Secret/RBAC/PVC | 变更时只同步该 ns，缩短窗口 |

首期：**定时 + 新集群上线全量**即可。

### 3.3 实现要点（保持简单）

- 镜像时清理 `uid` / `resourceVersion` / `ownerReferences` 等，保留 `name`、`labels`、`annotations`（可加 `argon.io/synced-from=master` 便于识别）  
- Secret / RBAC：字节级与主侧期望一致即可  
- PVC：仅当从侧不存在或 Spec 不一致时创建/提示；已绑定卷勿盲目改 StorageClass  
- 单 ns / 单集群失败记日志并继续，不中断整轮  

---

## 4. 改造清单

| 项 | 说明 |
|----|------|
| 新增「主→从」镜像同步 | 以主集群 K8s List/Get 为源，Apply 到 Running 工作集群 |
| 定时巡检 + WorkCluster Running 触发 | 保证运维改主集群后，从集群最终对齐 |
| 原 DB 驱动 `SyncNamespaceResourcesToWorkCluster` | **不再作为对账手段**；写路径可暂留，避免与镜像结果冲突即可 |
| `docs/08` 联调 | 直投前确认目标集群已完成至少一轮镜像 |

---

## 5. 验收

| 场景 | 期望 |
|------|------|
| 仅通过 Argon 创建资源 | 主、从均有对应配置（写路径或下一轮镜像） |
| 运维在主集群直接改 Secret / Role | 下一轮巡检后，各工作集群同名对象与主侧一致 |
| 运维在主集群新增 ImagePull/S3 Secret | 从集群出现同名同内容 Secret |
| 新工作集群 Running | 主集群各 backend ns 配置被镜像过去 |
| 直投 Job | 不因从集群缺 SA/Secret 失败 |

---

## 6. 结论

现有同步依赖 DB，无法覆盖「只改主集群 K8s」的场景。改造要点：**以主集群 backend Namespace 下的实际资源为源，镜像到工作集群**，用定时（及新集群上线）保证主从配置一致；DB 扇出不再承担最终对齐职责。
