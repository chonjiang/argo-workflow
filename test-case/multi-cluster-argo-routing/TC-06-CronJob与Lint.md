# TC-06 CronJob 与 Lint

| 项 | 内容 |
|----|------|
| 优先级 | **P1 必测** |
| 对应能力 | R7 |
| 预计 | 15 min |

## 目的

确认 CronJob 按 `workCluster` 路由并写 BackendInfo；Lint 走 Registry `Default()`（master）。

## 前置

- master / 工作集群 Argo 可用
- 控制台或 API 可创建 CronJob、触发 Lint

## 用例

### 6.1 CronJob → master（必过）

**步骤**

1. 创建 CronJob：`workCluster` = master（或空按产品默认）。
2. 查 `BackendInfo.WorkCluster`；在 master 查 CronWorkflow/实例。
3. 等待一次调度或手动触发一次（若产品支持）。

**期望**

- BackendInfo 指向 master UID
- CronWorkflow / 产生的 WF 在 master

### 6.2 CronJob → 工作集群（必过）

**步骤**

1. 创建 CronJob：`workCluster=<WC_UID>`。
2. 查 BackendInfo 与两侧集群资源。
3. Suspend/Resume/Delete CronJob（抽 1～2 个操作）。

**期望**

- BackendInfo = `<WC_UID>`；资源只在工作集群
- 控制面操作不串到 master

### 6.3 Lint → master Default（必过）

**步骤**

1. 对一份合法 Workflow 定义执行 Lint（请求不带 workCluster，与现协议一致）。
2. 对一份故意非法定义再 Lint 一次。

**期望**

- 合法：Lint 通过
- 非法：返回明确错误
- 不因工作集群宕机而导致 Lint 不可用（Default=master）

## 通过标准

- 6.1～6.3 全部通过
