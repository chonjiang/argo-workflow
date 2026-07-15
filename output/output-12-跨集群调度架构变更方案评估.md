# 调度架构变更方案评估

## 一、问题与决策

### 1.1 核心矛盾


| 维度     | 说明                                                                                                    |
| ------ | ----------------------------------------------------------------------------------------------------- |
| 根因     | 1. Argo 升级为v3.6+后，将任务pod状态同步信号收敛为同集群 `WorkflowTaskResult`； 2. Admiralty 仅同步 Pod phase/annotation，无法闭环 |
| 现状     | 若继续沿用当前Admiralty 跨集群方案，虽然本地工作集群可以正常工作，但是跨集群节点状态无法回显（如：Pod 已结束，Workflow 节点不推进）                         |
| 开源方案调研 | Argo / Admiralty 均无可用补丁；自研 TaskResult 桥接成本高、运维面大                                                      |


### 1.2 方案对比


| 方案                           | 与官方兼容 | 二开成本             | 与现网契合                 | 结论     |
| ---------------------------- | ----- | ---------------- | --------------------- | ------ |
| Admiralty + 自研 TaskResult 桥接 | 差     | 高                | 保留现架构                 | 不建议    |
| 停留 v3.5 / 版本分流               | 过渡    | 低                | 技术债                   | 不推荐长期  |
| **每集群 Argo + 应用层路由**         | **好** | **中（集中在 Argon）** | **workCluster 字段已具备** | **推荐** |


### 1.3 决策

**放弃 Admiralty Pod 级跨集群模型**，改为：

1. **每个工作集群部署一套独立的 Argo Workflows**（Controller + Server + CRD）；
2. **Argon 应用层按** `workCluster` **选择对应 Argo 端点**，将 Workflow CR 直接提交到目标集群；
3. Workflow / Pod / TaskResult 始终同集群闭环，与 v3.7 安全架构天然兼容。

## 二、改造前 vs 改造后

### 2.1 改造前（单一 Argo + Admiralty）

```mermaid
flowchart LR
    User[用户 / API] --> Argon[Argon Server]
    Argon -->|单一 gRPC| ArgoM[主集群 Argo]
    ArgoM --> WF[Workflow CR<br/>主集群]
    WF --> PodP[Proxy Pod]
    PodP -.Admiralty.-> PodD[Delegate Pod<br/>工作集群]
    PodD -.->|TaskResult 无法回传| WF
```



要点：

- `config.ArgoServerOpts` 全局唯一 URL；Job/CronJob/Lint 均走同一 `ArgoBackend`
- `workCluster` 只影响 Builder 注入的 `nodeSelector` / Admiralty annotations，**不切换 Argo 连接**
- Workflow Informer、日志/Event 查询固定主集群 kubeClient
- `BackendInfo` 仅存 `{namespace, name}`，无集群标识

### 2.2 改造后（每集群 Argo + 应用层路由）

```mermaid
flowchart TB
    User[用户 / API] --> Argon[Argon Server]
    Argon --> Router{按 workCluster 路由}

    Router -->|master| Argo0[主集群 Argo]
    Router -->|wc-01| Argo1[工作集群-01 Argo]
    Router -->|wc-02| Argo2[工作集群-02 Argo]

    Argo0 --> WF0[Workflow + Pod + TaskResult<br/>同集群闭环]
    Argo1 --> WF1[Workflow + Pod + TaskResult<br/>同集群闭环]
    Argo2 --> WF2[Workflow + Pod + TaskResult<br/>同集群闭环]
```



要点：

- 跨集群语义从「Pod 代理」变为「Workflow 定向提交」
- 不再依赖 Admiralty elect / proxy-delegate
- 状态回显、日志等落在执行集群本地 API；业务制品仍走 Argon Storage（写入 Workflow Spec），与是否配置 Controller 默认 `artifactRepository` 无关

### 2.3 部署拓扑

```
┌─────────────────┐     ┌──────────────────┐     ┌──────────────────┐
│  主集群 master  │     │  工作集群 wc-01  │     │  工作集群 wc-02  │
│  Argo WF 套件   │     │  Argo WF 套件    │     │  Argo WF 套件    │
│  + Argon Server │     │  （无 Argon）    │     │  （无 Argon）    │
└────────┬────────┘     └────────┬─────────┘     └────────┬─────────┘
         │                       │                        │
         └─────────── Argon 按 workCluster gRPC 路由 ──────┘
```

- Argon 控制面仍建议集中部署（主集群或独立管控面）
- 每个 WorkCluster 必备：Argo Controller、Argo Server、Workflow 相关 CRD、backend namespace / RBAC（业务制品仍由 Argon 写入 Workflow Spec，不依赖各集群单独手配 `artifactRepository`）

---

## 三、综合评估

### 3.1 收益


| 项        | 说明                                       |
| -------- | ---------------------------------------- |
| 兼容 v3.7+ | TaskResult 与 Workflow 同集群，根治跨集群回显问题      |
| 避免二开     | 不改 Argo / Admiralty 内核，不维护 TaskResult 桥接 |
| 职责清晰     | 「选哪套算力」上移到 Argon；K8s 内调度回归本集群标准能力        |
| 运维解耦     | 单集群 Argo 故障/升级不影响其他集群任务面                 |
| 升级路径     | 各集群可独立灰度到 v3.7，无需版本分流                    |


### 3.2 代价与复杂度


| 项                              | 说明                                                                                                                         |
| ------------------------------ | -------------------------------------------------------------------------------------------------------------------------- |
| **部署与运维**                      | 1. N 个 WorkCluster → N 套 Argo（CRD、Controller、Server、RBAC、可选归档库），工作集群从「纯工作 Pod」升级为「完整 Argo 执行面」；2. 版本升级、配置变更、故障恢复需按集群独立操作   |
| **Argo 控制面调用改造**               | 单 Argo / 单 kube 需改为按 `workCluster` 路由                                                                                      |
| **多集群任务状态的Informer机制**         | 由单集群 Informer 改为多集群 Informer，Argon 对每个 Running 集群维持 Workflow Watch；集群上下线需启停对应 Informer                                     |
| **可观测性（Metric / Log / Event）** | 1. 指标/日志/事件分散在多套 Argo 与多集群 kube，需按 `workCluster` 维度聚合与下钻；2. 告警、容量与排队（Pending/GPU）需按集群拆分并在 Argon 侧汇总，跨集群汇总同一命名空间失败率、耗时的成本上升 |
| **配置与接入治理**                    | 1. 新集群接入需同时满足：Argo 地址入 ConfigMap、Informer 拉起、执行面 Checklist 通过；2. 改 Argo 地址通常需重启 Argon                                      |


### 3.4 总体判断


| 维度     | 评估                                                      |
| ------ | ------------------------------------------------------- |
| 方向正确性  | **高**——直接消除 TaskResult 跨集群前提冲突                          |
| 改造可控性  | **中**——改动集中在 Argon Backend 路由与多集群 Informer，不碰引擎内核       |
| 最大不确定点 | 多集群 Argo 运维与 Informer 生命周期、迁移窗口双路径并存、工作集群完整 Argo 执行面就绪度 |
| 建议     | 作为跨集群能力的**主演进方向**；先定路由模型与 BackendInfo 契约，再排详细设计与分阶段落地   |


## 四、改造风险评估

> 前提：按「每集群 Argo + Argon Registry 路由」正确落地（含 BackendInfo、多 Informer、kube/日志路由、CronJob/Lint、Admiralty 注入下线等），至少要覆盖 **CronJob + Lint + Job 全生命周期 gRPC + Finalizer/wfClient + 配置启动 + Admiralty 下线 + Pod 查询**。


| 风险                       | 说明                                                                      | 缓解                                                                         |
| ------------------------ | ----------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| **Argo 运维面倍增**           | N 个 WorkCluster → N 套 Controller/Server/CRD，升级、故障、配置需分集群治理              | 统一部署清单与版本基线；按集群告警聚合                                                        |
| **工作集群执行面要求提高**          | 老方案子集群主要跑 delegate Pod；新方案须具备完整 Argo（CRD / Controller / Server / RBAC）。 | 接入 Checklist：CRD、Controller、Server、SA/`workflowtaskresults` 等；确认一键安装清单完整即可 |
| **多集群 Informer 连接与生命周期** | Argon 对每个 Running 集群维持 Workflow Watch；集群上下线需启停对应 Informer               | 与 WorkCluster Phase 联动；限制集群数量、监控 Watch 延迟                                  |
| **可观测割裂**                | 任务状态/指标分散在多套 Argo，排障需带集群维度                                              | 统一打 `workCluster` 标签；中心化看板按集群下钻                                            |


## 五、建议的落地顺序

```mermaid
flowchart LR
    A[1. 契约：WorkCluster↔ArgoEndpoint<br/>BackendInfo 扩展] --> B[2. Router + Job 读写路径]
    B --> C[3. 多集群 Informer / 日志路由]
    C --> D[4. CronJob / Lint / 资源同步]
    D --> E[5. 灰度：新集群直投<br/>并行下线 Admiralty]
```



1. **契约先行**：WorkCluster 元数据增加 Argo Server 地址；BackendInfo 增加 workCluster。
2. **主路径打通**：Create / Get / 控制面操作（Suspend 等）走 Router。
3. **观测闭环**：状态同步与日志按集群可达。
4. **周边对齐**：CronJob、Lint、工作集群 Argo 执行面验收。
5. **切流与退役**：新任务走直投；确认无 Admiralty 依赖后卸载组件。

---

## 六、结论

放弃 Admiralty、改为「每集群一套 Argo + Argon 按 workCluster 路由」，是在 **不二开引擎** 前提下，解决 v3.6+ TaskResult 与跨集群模型冲突的合理架构选择。

当前 Argon 已具备 `workCluster` 选择与 WorkCluster 注册体系，但 **Argo 调用面仍是单连接、单 Informer、单 kubeClient**——这是改造的主战场。业务侧对外 API 语义可保持稳定；正确落地后，残余风险主要在多集群运维面、Informer 生命周期与迁移切流窗口（详见 4.3），而非工作流 DAG 编译逻辑本身。

下一步可在本草案基础上展开：路由契约详细设计、Informer 方案选型、迁移与灰度计划。