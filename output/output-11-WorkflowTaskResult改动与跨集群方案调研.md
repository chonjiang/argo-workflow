# WorkflowTaskResult 改动与跨集群方案调研

> 调研对象：Argo Workflows v3.3.6 → v3.7.15；Admiralty v0.17.0  
> 关联文档：《output-10-新老版本下的任务状态回显同步问题说明》

---

## 1. Argo官方发版更新动机


| 阶段      | 版本                                                                                 | 内容                                                                                                                                         |
| ------- | ---------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| **引入**  | **v3.3**（2022-03，[PR #8000](https://github.com/argoproj/argo-workflows/pull/8000)） | 用 `WorkflowTaskResult` 替代 `patch pod`；**仍保留** pod patch fallback                                                                           |
| **配套**  | **v3.4**                                                                           | 仅支持 Emissary；SA 需 `workflowtaskresults` create/patch（[Workflow RBAC](https://argo-workflows.readthedocs.io/en/release-3.7/workflow-rbac/)） |
| **断裂点** | **v3.6**（[PR #13100](https://github.com/argoproj/argo-workflows/pull/13100)）       | **移除** legacy pod patch fallback；Controller 不再读 Pod annotation                                                                             |
| **延续**  | v3.7                                                                               | 沿用 v3.6 机制                                                                                                                                 |


**动机**：[Issue #3961](https://github.com/argoproj/argo-workflows/issues/3961)（安全）——`pods patch` 权限可被 `main` 容器滥用；改为独立 CR `WorkflowTaskResult`，缩小 SA 权限面。

**官方说明**：[Upgrading Guide](https://argo-workflows.readthedocs.io/en/release-3.7/upgrading/) 在 v3.3 / v3.4 / v3.6 各有专节。

---



## 2. Argo 官方有无解决方案或插件？

**没有**针对 Admiralty 跨集群 + TaskResult 的官方修复。

- **无** opt-in 恢复 pod patch（PR #13100 有用户请求，未见采纳）
- **无** ConfigMap / 环境变量可绕过
- **Executor Plugin** 只扩展模板类型，不介入 `wait` → TaskResult 链路

**相关但不同模型**：Controller `kubeConfig`（[文档](https://argo-workflows.readthedocs.io/en/release-3.7/workflow-controller-configmap/)）用于「Controller 在一个集群、**全部** Pod 在另一个集群」，不是 Admiralty 按 Pod delegate；社区 [Discussion #14971](https://github.com/argoproj/argo-workflows/discussions/14971) 反馈缺少可用示例。

---



## 3. Admiralty 官方有无解决方案？

**没有。**

- 文档仍描述 Pod 级 proxy/delegate 与 **status/annotation 同步**
- **无** WorkflowTaskResult、Emissary、Argo v3.6+ 适配说明
- [2019 集成博客](https://admiralty.io/blog/2019/01/17/running-argo-workflows-across-multiple-kubernetes-clusters/)（2020 年称「仍可用」）基于旧版 Pod annotation 模型，**未跟进 v3.6 变更**
- GitHub 上**未发现**相关补丁或插件

---



## 4. 社区 Issue 与解法

**有人遇到过，且场景与 Argon 几乎一致。**


| 来源                                                                                  | 要点                                                                                 |
| ----------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| [PR #13100 @dlemfh（2025-05）](https://github.com/argoproj/argo-workflows/pull/13100) | Admiralty cloud bursting；v3.6 前靠 pod patch + proxy 同步；v3.6 后失效；请求 opt-in → **无采纳** |
| [Issue #3696](https://github.com/argoproj/argo-workflows/issues/3696)               | 维护者 @alexec：**Argo 不支持 multi-cluster**；Admiralty 为社区方案                             |
| [Discussion #14971](https://github.com/argoproj/argo-workflows/discussions/14971)   | kubeConfig vs Admiralty；配置难落地                                                      |




### 4.1 社区解决方案

1. 跨集群任务留在 **v3.3.6 / v3.5**（有 fallback）
2. **Controller kubeConfig** 整集群远程执行（架构不同于 Admiralty per-pod）
3. **KubeStellar** 等同步 Workflow CR + 共享 Artifact
4. **自研**：目标集群 `wait` 回写源集群 TaskResult
5. **版本分流**：跨集群走老集群，本集群走 v3.7


| 方案                          | 思路                                                                 | 适用性                                                                                                                                            |
| --------------------------- | ------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| **Admiralty + 停留在 v3.5.x**  | 保留 pod patch fallback                                              | 过渡方案；v3.6+ 无效                                                                                                                                  |
| **Controller** `kubeConfig` | Controller 在管理集群，**全部 Pod 在单一远程集群** 创建；TaskResult 与 Workflow 同 API | 与「按 Pod Admiralty 分流」**架构不同**；需验证                                                                                                              |
| **KubeStellar**             | 同步 Workflow spec 至执行集群、status 回传控制面；配合共享 Artifact Store            | [Medium 文](https://dettori.medium.com/harnessing-the-power-of-multi-cluster-argo-workflows-with-kubestellar-9dd5582e76bb)；需独立组件，非 Admiralty 补丁 |
| **自研 / 定制**                 | 目标集群 wait 回写源集群 API；或 Controller 同步 TaskResult                     | Argon 升级场景下的 **实际可行方向**                                                                                                                        |
| **跨集群任务保留 v3.3.6 集群**       | 版本策略分流                                                             | 运维成本换兼容性                                                                                                                                       |


---

## 五、总结归纳

1. 跨集群问题根因是 **v3.6 安全架构变更** 与 **Admiralty Pod 级同步模型** 不兼容；
2. **Argo 官方不解决** Admiralty per-pod 跨集群 + TaskResult 的组合问题。
3. **Admiralty 官方未更新** 对 Argo v3.6+ 的集成说明。
4. **相同遭遇者存在**（PR #13100 @dlemfh），诉求为 opt-in pod patch，**未被采纳**。
5. **无「安装即用」补丁**；可行路径为 **换架构（kubeConfig / KubeStellar）** 或 **自研桥接 / 版本分流**。

---

## 六、升级建议

1. 短期：跨集群任务评估 **停留 v3.3.6 / v3.5** 或 **本集群执行**。
2. 中期：评估 **Controller kubeConfig 单远程集群** 或 **KubeStellar** 是否匹配 Argon 拓扑。
3. 长期：自研 **TaskResult 回写源集群** 或推动 Admiralty 扩展同步范围。

**总结**：跨集群问题根因是 **v3.6 安全架构变更** 与 **Admiralty Pod 级同步模型** 不兼容；Argo / Admiralty **均未提供官方补丁**；同类用户已在 PR #13100 反馈，官方未恢复 pod patch。