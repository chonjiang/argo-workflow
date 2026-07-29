# TC-02 master 路径 Job 全生命周期

| 项 | 内容 |
|----|------|
| 优先级 | **P0 阻断** |
| 对应能力 | R4 / R5 / R6（master） |
| 预计 | 15 min |

## 目的

确认投 master 时主路径可用，且 DB 写入 `BackendInfo.WorkCluster`（master UID）。

## 前置

- TC-01 已通过；`argoServers.master` 可用
- 准备一个可成功结束的简单 Job（sleep / hello 即可）

## 用例

### 2.1 创建并落库 BackendInfo（必过）

**步骤**

1. 创建 Job：`workCluster` 为空或显式 master UID。
2. 查 DB / API：`BackendInfo.Name`、`Namespace`、`WorkCluster`。
3. 在 **master** 集群执行：`argo get <wf> -n <BACKEND_NS>`。

**期望**

- Job Pending→Running→Succeeded（或预期终态）
- `BackendInfo.WorkCluster` = master 的 UID（非空）
- Workflow **仅**出现在 master；工作集群同名 ns 无该 WF

### 2.2 控制面与日志（必过）

**步骤**

对 2.1 的 Job（可用第二个 Running 中的 Job）依次：

1. Suspend → 确认 WF Suspended  
2. Resume → 恢复 Running  
3. 拉取带 Job UID 的日志（控制台/API GetLog）  
4. Stop 或等 Succeeded 后 Delete  

**期望**

- 各操作成功，无「backend not found / 串集群」类错误
- 日志能拉到；Delete 后 master 上 WF 删除（或按产品策略标记删除）

### 2.3 无 Admiralty 注入（必过）

**步骤**

1. 在 master 查看该 Workflow YAML：`annotations` / `nodeSelector` / `schedulerName`。

**期望**

- **无** `multicluster.admiralty.io/elect` 及直投路径已删除的 Admiralty 调度注入

## 通过标准

- 2.1～2.3 全部通过
