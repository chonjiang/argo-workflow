# 多集群路由与 Argo 升级上线方案

> 前置：多集群路由改造测试（TC-01～TC-06）已通过。  
> 范围：Argon 多集群直投上线 + Argo Workflows 现网 v3.3.6 → 目标 v3.7。  
> 详评见 `[output/output-17](../output/output-17-上线顺序评估-Argon路由与Argo升级.md)`；实现见 `[docs/11](11-多集群Argo路由改造工程化落地实现.md)`。

---

## 1. 原则

1. **先完成工作集群侧准备，再在 master 上线 Argon 路由；路由上线后再按集群升 master Argo。**
2. **仍有 Admiralty 跨集群任务时，master Argo 不得升到 3.6+。**
3. **按集群灰度直投，禁止路由切流与全网升版本叠在同一窗口。**

---

## 2. 上线顺序

现网工作集群已在跑（Admiralty）。正式改 master 上的 Argon 之前，先把各工作集群 Argo、ns 资源与连通配置准备齐全。

```mermaid
flowchart LR
    S1["① 工作集群准备<br/>Argo + ns 同步 + 连通"] --> S2["② Argon 路由上线<br/>master 路径等价现网"]
    S2 --> S3["③ 灰度直投<br/>绕开 Admiralty"]
    S3 --> S4["④ 下线 Admiralty"]
    S4 --> S5["⑤ master Argo<br/>3.3.6 → 3.7"]
```




| 步骤  | 动作                                                                                         | 通过标准                                                          |
| --- | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------- |
| ①   | 各工作集群安装本地 Argo；backend ns 资源同步；kubeconfig / WorkCluster / `argoServers` 条目准备就绪（docs/12、13） | 目标集群 Argo 冒烟通过；从 master 网络可达 gRPC；1.22 集群试 3.7 结论已记录          |
| ②   | 部署 Argon 路由版本；ConfigMap 写入已备好的 `argoServers`（含 `master` 与目标 WC）                            | Registry 正常；master 路径 Job/Cron/控制面与现网等价（TC-01/02）；**先不切直投流量** |
| ③   | 按业务/命名空间灰度：`workCluster=<WC_UID>` 直投                                                       | WF 仅在目标集群；无 Admiralty elect；状态/日志闭环（TC-03/04）                 |
| ④   | 直投稳定后，等 Admiralty **在途清零**，再卸载 / 停用 Admiralty                                              | 无 proxy-delegate 在途；无新任务再走 Admiralty                          |
| ⑤   | 升级 master Argo 3.3.6 → 3.7                                                                 | 本集群任务正常；默认值按 output-9 对齐                                      |


回滚：步骤 ②～③ 可将流量切回 master / 回滚 Argon；**⑤ 前**勿升 master（升到 3.7 后不可再靠 Admiralty 回滚跨集群）。步骤 ① 为旁路准备，一般不影响现网 Admiralty 在途任务。

---



## 3. 风险与约束



### 3.1 K8s v1.22.5 工作集群（暂无升级计划）

官方 3.7 仅测 K8s 1.31 / 1.33，不保证兼容 1.22。


| 做法     | 说明                                                      |
| ------ | ------------------------------------------------------- |
| 先试 3.7 | 该集群装 3.7 冒烟；跑通则纳入直投灰度（发版注明非官方支持）                        |
| 不通则退   | 改装 3.3.6 或 3.4 再直投；或该集群暂留 Admiralty（期间 master 不得升 3.6+） |




### 3.2 安装工作集群 Argo 对在途 Pod

```
一般不影响。在途为 Admiralty delegate，不归本地 Argo 管。低峰安装、独立 argo ns，装完观察在途任务。
```

### 3.3 上线后对 Admiralty 老任务

一般可跑完。无 `BackendInfo.WorkCluster` 的老任务控制面走 master，不会自动搬家。

禁止：Admiralty 在途未清时卸组件；仍有 Admiralty 依赖时升 master 到 3.6+；对在途老 Job 盲目批量 Resubmit。

### 3.4 Argon 重启与工作集群断连（Informer）问题

直投后每个 Running 工作集群各有一套 Workflow Informer；状态靠 List/Watch 写 DB，**不负责**在目标集群启停 Pod。


| 场景                             | 任务执行                 | 状态回显                                     | 运维动作                                  |
| ------------------------------ | -------------------- | ---------------------------------------- | ------------------------------------- |
| Argon 发版 / 改配置重启               | 各集群在途 WF/Pod **继续跑** | 短暂停更；起来后 List+Watch **补齐**               | 看日志有无某集群 `Informer, skip`；有则修好连通后再滚一次 |
| 运行中某集群连接中断                     | 该集群本地任务 **一般继续**     | 该集群回显停在断连前；新提交/控制面打该集群会失败                | 等连接恢复                                 |
| 连接恢复（Informer 断网前已 Start）      | 无影响                  | Reflector **自动重连**并补同步，通常 **无需**重启 Argon | 确认 phase 追上即可                         |
| 连接恢复（启动时该集群被 skip）             | 无影响                  | **不会**热补建 Informer，回显一直空                 | **必须重启 Argon**                        |
| 改 `argoServers` / 新 Running 集群 | —                    | Informer **非热更新**                        | 重启 Argon 后才生效                         |


发版后抽查各集群 Running/刚结束 Job 的 phase 是否对齐；若某集群长期不追，优先查启动 skip 日志。

---



## 4. 已知局限（不阻断上线）


| 项                                                         | 行为                                  |
| --------------------------------------------------------- | ----------------------------------- |
| `GetArgonJobPod` / `GetArgonJobPodEvents` / `WatchEvents` | 无 Job UID，仍查 master                 |
| Informer                                                  | 非热更新；改 `argoServers` / 新集群需重启 Argon |
| Resubmit                                                  | 先删后建；目标不可达可能中间态                     |


---



## 5. 验收清单

- [ ] ① 工作集群 Argo / ns 同步 / 连通准备完成（含 1.22 试 3.7 结论）  
- [ ] ② Argon 路由上线，master 路径回归通过  
- [ ] ③ 直投灰度：资源落点、状态、日志正确，无串集群  
- [ ] ④ Admiralty 在途清零并下线完成  
- [ ] ⑤ master 升 3.7 通过  