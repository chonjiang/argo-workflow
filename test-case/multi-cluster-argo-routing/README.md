# 多集群 Argo 路由 — 上线前测试验收手册

面向已部署 `feature/multi-cluster-argo-routing` 的测试集群，验收 Argon 按 `workCluster` **直投**目标集群 Argo（R1–R10）。

**不测**：复杂 Workflow 编排能力（见 `argo-workflow-basic`）；ns-sync 组件内部实现（docs/12）；生产 Admiralty 下线切流（R11 运维专项）。

---

## 1. 验收目标（必须全部通过）

| # | 目标 | 对应用例 |
|---|------|----------|
| A | 仅 `argoServers`（含 `master`）可启动；Registry 按 Name→UID 建连 | TC-01 |
| B | `workCluster=master`：行为与改造前一致，写入 `BackendInfo.WorkCluster` | TC-02 |
| C | `workCluster=工作集群`：WF **只**在目标集群；无 Admiralty elect；状态/日志正常 | TC-03 |
| D | Suspend / Resume / Stop / Terminate / Retry / Delete / 带 Job UID 日志 **不串集群** | TC-04 |
| E | 旧任务无 `BackendInfo.WorkCluster` → 控制面打 **master**；Resubmit 按 `job.WorkCluster` 直投并回写 | TC-05 |
| F | CronJob 路由与 BackendInfo；Lint 走 master Default | TC-06 |

---

## 2. 优先级与执行顺序

| 优先级 | 用例 | 说明 |
|--------|------|------|
| **P0 阻断** | TC-01 → TC-02 → TC-03 → TC-04 | 不过则不可上线 |
| **P1 必测** | TC-05 → TC-06 | 兼容与控制面补齐；不过需评估风险后决策 |
| 已知局限 | 见 §5 | 记入发版说明，**不设独立用例** |

建议一次完整跑通约 **60～90 min**（含等待 Job 结束）。

---

## 3. 环境前置（测前一次性确认）

| 检查项 | 通过标准 |
|--------|----------|
| Argon 镜像/版本 | 已部署路由分支；Pod Running |
| ConfigMap | `argoServers` 至少含 `master`；直投场景另含工作集群（key = DB `name`） |
| DB WorkCluster | master + 至少一个工作集群 `phase=Running`，kubeconfig/Secret 可用 |
| 工作集群 Argo | 目标集群已装 Argo server/controller，Argon 可 gRPC 连通 |
| backend ns 资源 | 直投前目标集群业务 ns 的 SA/Role/Secret/PVC 已就绪（docs/12） |
| 观测手段 | 可查 Argon API/控制台、两边 `kubectl`/`argo`、Argon 启动日志 |

```bash
# 配置与进程
kubectl -n argon get cm argon-server-configmap -o yaml | grep -A20 argoServers
kubectl -n argon logs deploy/<argon-server> --tail=200 | grep -iE 'argoServers|registry|Fatal|Informer|skip'

# 两侧 Argo（示例）
argo list -n <backend-ns>          # master 上下文
argo list -n <backend-ns> --context <work-cluster>   # 工作集群
```

**占位符（全文统一）**

| 符号 | 含义 |
|------|------|
| `<WC_NAME>` / `<WC_UID>` | 工作集群 Name / UID |
| `<NS>` | Argon 业务 Namespace |
| `<BACKEND_NS>` | 对应 K8s backend 命名空间 |
| `<JOB_UID>` | 创建后的 Job UID |

---

## 4. 用例一览

| 编号 | 文档 | 优先级 | 预计 |
|------|------|--------|------|
| TC-01 | [TC-01-配置启动与Registry.md](./TC-01-配置启动与Registry.md) | P0 | 15 min |
| TC-02 | [TC-02-master路径Job全生命周期.md](./TC-02-master路径Job全生命周期.md) | P0 | 15 min |
| TC-03 | [TC-03-工作集群直投与状态闭环.md](./TC-03-工作集群直投与状态闭环.md) | P0 | 20 min |
| TC-04 | [TC-04-控制面操作不串集群.md](./TC-04-控制面操作不串集群.md) | P0 | 20 min |
| TC-05 | [TC-05-旧任务fallback与Resubmit.md](./TC-05-旧任务fallback与Resubmit.md) | P1 | 15 min |
| TC-06 | [TC-06-CronJob与Lint.md](./TC-06-CronJob与Lint.md) | P1 | 15 min |

---

## 5. 已知局限（发版说明，不阻塞本手册 P0）

| 项 | 行为 |
|----|------|
| `GetArgonJobPod` / `GetArgonJobPodEvents` / `WatchEvents` | 请求无 Job UID，仍查 **master** |
| Informer | 非热更新；新 Running 集群 / 改 `argoServers` 需 **重启 Argon**；启动不可达则 skip |
| Resubmit | 先删旧 WF 再按 `job.WorkCluster` 建；目标集群不可达可能留下中间态——测前保证集群 Running 且在 Registry 内 |
| 配置 breaking | 缺少 `argoServers.master` → 启动 Fatal |

---

## 6. 签字栏

| 角色 | 结果（P0 全过 / 有条件通过 / 不通过） | 签字 | 日期 |
|------|----------------------------------------|------|------|
| 测试 | | | |
| 开发 | | | |
| 运维 | | | |
