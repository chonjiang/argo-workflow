# TC-05 旧任务 fallback 与 Resubmit

| 项 | 内容 |
|----|------|
| 优先级 | **P1 必测** |
| 对应能力 | R5 resolveBackend 约定 |
| 预计 | 15 min |

## 目的

确认历史任务（无 `BackendInfo.WorkCluster`）控制面强制走 **master**；Resubmit 按 `job.WorkCluster` 直投并回写 BackendInfo。

## 前置

- master 与工作集群均可用
- 能构造或找到一条 `BackendInfo.WorkCluster` 为空、但 master 上仍有对应 WF 的旧 Job（可用测试库直接改字段模拟，**仅测试环境**）

## 用例

### 5.1 旧任务控制面 → master（必过）

**步骤**

1. 准备旧 Job：`BackendInfo.WorkCluster` 为空；WF 实际在 master（模拟 Admiralty 时代遗留）。
2. 对该 Job 做 Get 详情 / Suspend 或拉带 UID 日志（选 1～2 个只读或可恢复操作）。
3. 观察请求打到的集群（argo/kubectl 与日志）。

**期望**

- 操作针对 **master** 上的 WF
- **不会**仅因 `job.WorkCluster` 指向工作集群就把控制面打到工作集群（避免误操作）

### 5.2 Resubmit 直投并回写（必过）

**步骤**

1. 取一条 Job：`job.WorkCluster=<WC_UID>`（可与 5.1 同一条，或新建后手动清空 BackendInfo.WorkCluster 再 Resubmit）。
2. **确认** `<WC_UID>` 仍 Running 且在 Registry 内，再执行 Resubmit。
3. 查新 `BackendInfo.WorkCluster` 与 WF 落点。

**期望**

- 新 WF 在工作集群；`BackendInfo.WorkCluster=<WC_UID>`
- 旧 master WF 按 Resubmit 逻辑删除/替换，无双集群各留一份「当前」WF

### 5.3 Resubmit 前置风险（知晓项）

**步骤**

1. 阅读发版说明：Resubmit 先删后建；目标不可达可能中间态。
2. （可选）在测试环境临时摘掉工作集群 `argoServers` 条目并重启后对 Job Resubmit——**仅作风险演示，测完必须恢复**。

**期望**

- 团队知悉该风险；正式验收以 5.2 在健康集群上通过为准
- 若做可选演示：应失败且可说明现象；恢复环境后 5.2 仍可通过

## 通过标准

- 5.1、5.2 通过；5.3 已阅知并在报告勾选
