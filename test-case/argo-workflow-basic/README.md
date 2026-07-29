# Argo Workflows 测试用例集

面向新集群 v3.7.15 升级验证，覆盖中度至超复杂场景。

## 用例一览

| 编号 | 文档 | 复杂度 | 预计耗时 | 主要覆盖 |
|---|---|---|---|---|
| TC-01 | [TC-01-中度-DAG并行参数传递.md](./TC-01-中度-DAG并行参数传递.md) | ★★★ | 3～5 min | DAG、并行、参数传递 |
| TC-02 | [TC-02-中度-重试策略与瞬时故障恢复.md](./TC-02-中度-重试策略与瞬时故障恢复.md) | ★★★ | 2～4 min | 重试策略、失败可观测 |
| TC-03 | [TC-03-高度-Map并行分片与长耗时任务.md](./TC-03-高度-Map并行分片与长耗时任务.md) | ★★★★ | **12～15 min** | Map 分片、长耗时、Pod 回收 |
| TC-04 | [TC-04-高度-多模板类型与Semaphore并发控制.md](./TC-04-高度-多模板类型与Semaphore并发控制.md) | ★★★★ | 8～10 min | container/script、Semaphore、Cron |
| TC-05 | [TC-05-超复杂-多阶段故障注入与可观测性全链路.md](./TC-05-超复杂-多阶段故障注入与可观测性全链路.md) | ★★★★★ | **20～30 min** | 故障注入、超时、Exit Handler、Admiralty |

## 建议执行顺序

1. TC-01 → TC-02（验证基础编排与重试）
2. TC-04（验证 Semaphore，需先创建 ConfigMap）
3. TC-03（长耗时并行，观察 Pod 回收）
4. TC-05（全链路可观测性，含故意失败）

## 通用前置

- 所有用例在 **`argon`** 命名空间运行，ServiceAccount 为 **`argon-argo-workflow`**
- 确保 `argon` 命名空间已创建 SA、RBAC 及 `imagePullSecrets`

```bash
# 确认镜像可用
crictl pull hub.imgo.tv/argon/alpine:3.19

# 确认 CLI 与集群连通
argo list -n argon
```

## 批量提交

```bash
# 从各 md 文档中提取 YAML 保存为独立文件后：
for f in tc01.yaml tc02.yaml tc03.yaml tc04.yaml tc05.yaml; do
  argo submit -n argon "$f"
done
```
