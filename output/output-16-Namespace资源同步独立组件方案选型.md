# 工作集群 Namespace 资源同步方案选型（独立组件）

> 前提调整：同步能力与 Argon **解耦**，单独部署；以标签/注解选择同步范围；以**主集群 K8s 实际配置**为源，实时对齐到工作集群。  
> 本文只做选型与推荐，不含详细改造设计。

---

## 1. 目标与约束

| 项 | 说明 |
|----|------|
| 目标 | 主集群 backend Namespace 及依赖配置，与已加入同步的工作集群保持一致 |
| 权威源 | **主集群 K8s**（运维直接改主集群，从集群也应对齐） |
| 与 Argon | **进程与发版解耦**；Argon 只负责打标/建 ns 等平台动作，不负责跨集群镜像 |
| 选择方式 | 给 Namespace 打特定 **label / annotation** 表示参与同步 |
| 时效 | **实时**（Watch/Informer）+ 周期全量对账兜底 |
| 规模 | 工作集群个位数；同步的是配置类资源，不是业务 Workload 全量复制 |

同步内容（建议首期）：Namespace、SA、Role、RoleBinding、Secret、PVC Spec（不对齐卷数据）。

---

## 2. 选型思路：三种独立组件形态

在「必须独立部署、主→从、标签择选」前提下，常见三类做法：

```mermaid
flowchart TB
    subgraph A["方案 1：自研 Sync Controller（推荐）"]
        L1["Label 选 Namespace"] --> W1["Watch 主集群"]
        W1 --> P1["Apply 到工作集群"]
    end
    subgraph B["方案 2：开源通用同步器"]
        L2["CR / Mapping 声明"] --> W2["Sinker / DR-Syncer 等"]
        W2 --> P2["按 CR 投影资源"]
    end
    subgraph C["方案 3：多集群平台"]
        L3["PropagationPolicy 等"] --> W3["Karmada / OCM"]
        W3 --> P3["平台级分发"]
    end
```

### 方案 1：自研 Label 驱动 Sync Controller

独立 Deployment（建议跑在主集群），持有主集群 + 各工作集群 kubeconfig。

**工作方式：**

1. 用 label 决定「哪些 Namespace 要同步」（见下文推荐约定）。  
2. Informer Watch 主集群中这些 Namespace 下的约定资源（可配置 GVK 白名单）。  
3. 变更后立即 CreateOrUpdate 到对应工作集群同名 Namespace；定时 List 做一次全量对账。  
4. 对象打同步标记（如 `sync.argon.io/mirrored=true`），便于识别与冲突处理。

| 优点 | 缺点 |
|------|------|
| 与 Argon 完全解耦，边界清晰 | 需自研并维护一小组件 |
| Label 扩展同步范围，无 CRD 也能跑 | 能力边界要自己划清（白名单、是否级联删除） |
| Watch 实时 + 对账兜底，模型简单 | — |
| 资源类型、集群列表均可配置扩展 | — |

### 方案 2：引入开源跨集群同步器（Sinker / DR-Syncer 等）

用现成 Operator + `ResourceSync` / `NamespaceMapping` 一类 CR，声明源/目标集群与资源类型。

| 优点 | 缺点 |
|------|------|
| 少写同步核心代码 | 每个 ns/映射常要 CR，**和「打个 label 就同步」不够贴** |
| 社区已处理部分漂移场景 | 依赖外部项目版本与活跃度；排障多一层 |
| | 能力常偏 DR/单对象投影，和「整 ns 配置镜像」要额外拼装 |

适合：已有统一多集群同步平台、愿以 CR 为唯一声明入口。  
对本需求（Argon 租户 ns 多、希望 label 即加入）：运维与扩展成本通常高于方案 1。

### 方案 3：上多集群平台（Karmada / OCM 等）

用 PropagationPolicy / ManifestWork 做资源分发。

| 优点 | 缺点 |
|------|------|
| 平台级能力完整 | 引入整套控制面，**明显过重** |
| | 与「只同步 backend ns 配置」目标不匹配 |

**本期不推荐。**

---

## 3. 推荐方案

**推荐方案 1：独立部署的 Label 驱动 Sync Controller（主集群 Watch → 工作集群 Apply）。**

依据：

1. **解耦**：同步生命周期、扩缩、故障与 Argon 发版分离。  
2. **权威源正确**：跟主集群 K8s，不跟 Argon DB，覆盖运维直改主集群。  
3. **简单**：无多集群平台、无强制 CRD；核心就是「选 ns → Watch → Apply → 对账」。  
4. **易扩展**：加资源类型 = 改白名单；加工作集群 = 加 kubeconfig；加/减同步范围 = 打/摘 label。

开源同步器留作备选：仅当团队已标准化该类 CR、且不愿维护自研控制器时再评估。

---

## 4. Label 约定（推荐）

用户期望「先给工作集群 Namespace 打标」。推荐用**从侧 opt-in（订阅）**，语义直观：

| 位置 | Label（示例） | 含义 |
|------|----------------|------|
| **工作集群** Namespace | `sync.argon.io/enabled=true` | 该 ns **接受**与主集群同名 ns 的配置同步 |
| 主集群 Namespace | （可不打） | 默认同名即源；若需限制源范围，可再加 `sync.argon.io/source=true` |
| 同步下来的对象 | `sync.argon.io/mirrored=true` | 由 Sync Controller 写入，避免误删/误改策略混乱 |

```mermaid
flowchart LR
    WC["工作集群 ns<br/>enabled=true"] -->|"订阅同名"| Sync["Sync Controller"]
    Master["主集群同名 ns<br/>实际资源"] -->|"Watch / List"| Sync
    Sync -->|"CreateOrUpdate"| WC
```

流程简述：

1. Argon（或运维）在工作集群创建/确保 backend ns，并打上 `sync.argon.io/enabled=true`。  
2. Sync Controller 发现该订阅后，以主集群同名 Namespace 为源，实时镜像白名单资源。  
3. 摘掉 label → 停止对该 ns 的同步（已有对象是否清理由策略配置，首期建议**不自动删除**）。

若更希望「主侧一处打标、推到所有工作集群」，可改为仅主集群打 `enabled=true`、从侧全量接收；扩展性略差（无法按集群选择订阅）。**默认仍建议从侧 opt-in**，与「给工作集群 ns 打标」一致。

---

## 5. 组件边界（与 Argon 如何分工）

| 职责 | Argon | Sync Controller |
|------|-------|-----------------|
| 租户 / Job / Argo 路由 | ✓ | |
| 在工作集群创建 backend ns 并打同步 label | ✓（或由安装流程打） | |
| 主→从配置镜像、漂移修复 | | ✓ |
| 读 Argon DB 拼装 Secret/PVC | 不再作为跨集群对齐手段 | 不依赖 DB |

Argon 现有 DB 扇出逻辑：独立组件落地后应**下线或关闭**，避免与镜像双写冲突。

---

## 6. 部署与扩展要点（选型级）

| 项 | 建议 |
|----|------|
| 部署位置 | 主集群 Deployment；Secret 存各工作集群 kubeconfig |
| 实时性 | Informer Watch 主集群；失败重试 + 周期全量对账（如 10min） |
| 资源白名单 | 配置项：`Secret,ServiceAccount,Role,RoleBinding,PersistentVolumeClaim` 等 |
| PVC | 只同步 Spec；明确不保证数据面 |
| 扩展 | 新集群：加 kubeconfig；新资源类型：加 GVK；暂停某 ns：去掉 label |

---

## 7. 结论

| 方案 | 结论 |
|------|------|
| 自研 Label 驱动 Sync Controller | **推荐**：解耦、主从一致、实现与运维模型最简单，易按 label/白名单扩展 |
| 开源 Sinker / DR-Syncer 等 | 备选；与「打 label 即整 ns 同步」契合度一般，CR 与依赖成本更高 |
| Karmada / OCM | 不推荐：过重 |

**最合理且简单易维护的路径**：单独部署一个 **Label 驱动的 Namespace 配置同步控制器**——工作集群 Namespace 打标订阅，控制器 Watch 主集群同名命名空间并实时 Apply 到从集群，辅以周期对账；Argon 只负责业务与打标，不再内嵌跨集群镜像。

完整组件设计已归档 → [`docs/10-Namespace资源同步独立组件方案设计.md`](../docs/10-Namespace资源同步独立组件方案设计.md)。
