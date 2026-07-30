# 上线顺序评估：Argon 多集群路由 vs Argo Workflows 版本升级

> 背景：多集群 Argo 路由改造测试用例（TC-01～TC-06）已通过，准备生产上线。  
> 需同时推进两件事：**Argon 多集群调度架构改造**、**Argo Workflows 版本升级（现网 v3.3.6 → 目标 v3.7）**。  
> 本文评估先后顺序与推荐切流路径。  
> 关联：[`docs/05`](../docs/05-新老版本下的任务状态回显同步问题说明.md)、[`docs/07`](../docs/07-多集群调度架构变更方案评估.md)、[`docs/11`](../docs/11-多集群Argo路由改造工程化落地实现.md)、测试手册 `test-case/multi-cluster-argo-routing/`。

---

## 一、结论

**先上 Argon 多集群路由改造，再按集群升级 Argo 到 v3.7；禁止在仍依赖 Admiralty 跨集群的前提下，先把跨集群执行路径升到 Argo 3.6+。**

| 顺序 | 判定 | 原因 |
|------|------|------|
| 先升 Argo（架构仍走 Admiralty） | ❌ 不可取 | 3.6+ 强制同集群 `WorkflowTaskResult`；Admiralty 只同步 Pod，跨集群状态回显断裂 |
| **先上 Argon 路由，再按集群升版本** | ✅ 推荐 | master 可暂留 3.3.6 保等价；工作集群全新装 3.7 直投；切流可控、可回滚 |
| 两边同时全量切 | ⚠️ 不推荐 | 变更面过大，故障难归因 |

---

## 二、为何不能「先升 Argo」

### 2.1 现网模型

```text
用户 → Argon → 单一 master Argo (v3.3.6)
                    ↓ Workflow CR 在主集群
                    ↓ Admiralty proxy/delegate
              工作集群执行 Pod
```

- `workCluster` 目前主要影响 Builder 注入的调度/Admiralty 注解，**不切换 Argo 连接**。
- 跨集群完成信号在 v3.3.6 可依赖 Pod annotation 兜底，故现网尚可工作。

### 2.2 升级后的冲突

Argo ≥ 3.6 将任务完成收敛为同集群 `WorkflowTaskResult`：

- **本集群任务**：状态回显正常。
- **Admiralty 跨集群**：Pod 已结束，Workflow 节点不推进（TaskResult 无法回传到源集群 Controller）。

因此：**版本先升、架构不动 = 本集群可能尚可，工作集群路径直接坏。**  
多集群「每集群一套 Argo + Argon 按 `workCluster` 直投」正是为解开该死结（见 docs/07）。

---

## 三、为何「先改 Argon」更稳

| 维度 | 说明 |
|------|------|
| 兼容面 | 对外 API 基本不变；可先只开 **master 路径**，行为与改造前接近（TC-02 已验） |
| 版本策略 | 工作集群可 **全新部署 v3.7**，无需在 Admiralty 模型上原地升 master |
| 风险隔离 | 路由问题与版本默认值漂移（POD_NAMES、指标名等）可分开验收，避免一次排障两套根因 |
| 回滚 | Argon 回滚镜像/配置即可退回单 Argo；master 未升版本时回滚成本更低 |

---

## 四、推荐上线顺序

```mermaid
flowchart LR
    A["1. 工作集群准备<br/>Argo + ns 同步 + 连通"] --> B["2. 上线 Argon 多集群路由<br/>master 路径等价现网"]
    B --> C["3. 灰度：新任务直投工作集群<br/>绕开 Admiralty"]
    C --> D["4. 在途清零后<br/>下线 Admiralty（R11）"]
    D --> E["5. 升级 master<br/>Argo 3.3.6 → 3.7"]
```

### 步骤说明

| # | 动作 | 通过标准 | 备注 |
|---|------|----------|------|
| 1 | 各工作集群安装本地 Argo；backend ns 资源同步；kubeconfig / WorkCluster / `argoServers` 条目备齐 | 目标集群 Argo 冒烟通过；master 可达其 gRPC（docs/12、13） | 现网 WC 已在跑；正式改 master 前先做准备。1.22 见 §7.1：先试 3.7 |
| 2 | 部署 Argon 路由分支；ConfigMap 写入已备好的 `argoServers` | master 路径 Job/Cron/控制面与现网等价；Registry 启动正常（TC-01/02） | **先不切直投**；准备工作未完成勿上 Argon 路由 |
| 3 | 灰度：选定业务/命名空间，`workCluster=<WC_UID>` 直投 | WF **只**在目标集群；无 Admiralty elect；状态/日志闭环（对齐 TC-03/04） | 出问题可把流量切回 master / 暂缓直投 |
| 4 | 直投稳定、Admiralty **在途清零**后，卸载 / 停用 Admiralty（R11） | 无 proxy-delegate 在途；无新任务再走 Admiralty | 先于 master 升级，避免 3.7 下误用跨集群 |
| 5 | 升级 **master** Argo 3.3.6 → 3.7 | 本集群任务状态/日志正常；配置按 output-9 对齐默认值漂移 | Admiralty 已下线后再升；升后不可再靠 Admiralty 回滚跨集群 |

### 明确禁止

- 在 Admiralty 仍承载跨集群任务时，将 **master Argo 升到 3.6+** 并继续把工作集群任务提交到 master Workflow。
- 将「Argo 全网升级」与「Argon 全量直投切流」叠在同一变更窗口，不做灰度。

---

## 五、与已知局限的关系

上线本方案 **不要求** 先修下列项（记入发版说明即可，见测试手册 §5 / `.spec/05-功能缺口说明.md`）：

| 项 | 行为 |
|----|------|
| `GetArgonJobPod` / `GetArgonJobPodEvents` / `WatchEvents` | 请求无 Job UID，仍查 master |
| Informer 非热更新 | 新 Running 集群 / 改 `argoServers` 需重启 Argon |
| Resubmit 中间态 | 目标集群不可达时可能残留；切流前保证集群 Running 且在 Registry 内 |

若产品强依赖跨集群 Pod/Event 查询，应另排专项，**不阻断**本次直投上线。

---

## 六、验收与观测建议

| 阶段 | 关注点 |
|------|--------|
| 工作集群准备 | 本地 Argo 冒烟；ns 资源；gRPC 连通；1.22 试 3.7 结论 |
| Argon 路由上线 | 启动日志 Registry；master 创建 Job 的 `BackendInfo.WorkCluster`；控制面不串集群 |
| 工作集群直投灰度 | 目标集群 `argo list`；无 Admiralty 注解；节点状态推进；日志按 Job UID 可达 |
| 卸 Admiralty | 确认无在途 proxy/delegate；新任务 100% 直投或仅 master 本集群 |
| master Argo 升级 | Admiralty 已下线后执行；对齐 POD_NAMES 等配置；本集群任务回归 |

建议保留老集群 / 旧 Argon 镜像观察窗口，达标后再全量切换。

---

## 七、三项上线风险补充评估

### 7.1 工作集群 K8s v1.22.5 能否跑 Argo 3.7？

**事实：** 官方 3.7 只测了 K8s **1.31 / 1.33**，**不保证**兼容 1.22；该业务集群暂无 K8s 升级计划。

**做法：先在该集群装 3.7 做联调/冒烟，用结果决定。**

| 结果 | 下一步 |
|------|--------|
| 跑通（安装正常、直投 Job 能跑完、状态/日志正常） | 可按 3.7 直投灰度；接受「非官方支持」风险，发版说明注明 |
| 跑不通 | 改装 **Argo 3.3.6 或 3.4** 再直投（历史上对 1.22 有支持记录）；或该集群暂留 Admiralty |

**底线：** 无论 3.7 还是旧版，只要该集群还靠 **Admiralty + master**，**master 就不能升到 3.6+**。直投跑通 → 卸 Admiralty → 再升 master。

冒烟建议：独立 `argo` ns 安装 → 提交一条简单 Workflow → 看 Running→Succeeded 与日志；确认不影响 Admiralty 在途任务后再开业务灰度。

---

### 7.2 工作集群安装新 Argo，会影响正在跑的任务 Pod 吗？

**结论：一般不会。** 在途是 Admiralty delegate，不归本地 Argo 管；正常只加 CRD/Controller/Server、不改 Admiralty、不覆盖业务资源即可。建议低峰安装、独立 `argo` ns，装完观察在途任务。

---

### 7.3 新路由上线后，会影响在途 / Admiralty 老任务吗？

**结论：一般可跑完。** 无 `BackendInfo.WorkCluster` 的老任务控制面走 **master**（`resolveBackend` fallback），不会自动搬家。

**红线：** Admiralty 在途未清时卸组件；仍有 Admiralty 依赖时升 master 到 3.6+；对在途老 Job 盲目批量 Resubmit（会按新路径重建）。

---

## 八、一句话

**架构先解锁安全升级路径，版本后跟；先升版本会踩死 Admiralty 跨集群。**  
落地节奏：**工作集群准备（装 Argo / ns 同步，1.22 先试 3.7）→ Argon 路由上线 → 直投灰度 → 卸 Admiralty → 升 master**。
