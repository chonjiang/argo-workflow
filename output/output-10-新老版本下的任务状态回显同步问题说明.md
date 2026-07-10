# Argo Workflow 新老版本下任务状态回显同步问题说明

> 适用版本：v3.3.6（基线）→ v3.7.15（目标）  
> 关联场景：Argon 平台本集群调度、Admiralty 跨集群调度

---

## 背景与问题

Argon 平台将 Argo Workflows 从 **v3.3.6** 升级至 **v3.7** 后，本集群任务状态回显正常；在 **Admiralty 跨集群**场景下，任务 Pod 在 Kubernetes 中已结束，Workflow 节点状态却无法同步至 Dashboard。

根因在于：**v3.3.6 与 v3.7 采用了不同的任务完成上报与 Controller 收敛机制**。本集群场景下两种机制均可形成闭环；跨集群场景下，Admiralty 的 Pod 级反馈环无法承载 v3.7 的 `WorkflowTaskResult` 模型，导致状态回显断裂。

---

## 一、v3.3.6 状态同步机制

### 1.1 核心模型

v3.3.6 以 **Pod 状态 + Pod Annotation** 作为任务完成的主信号，`WorkflowTaskResult` 为辅助通道；当 TaskResult 写入失败时，executor 可 **fallback 至 patch Pod annotation**。


| 信号来源                                           | 作用                         |
| ---------------------------------------------- | -------------------------- |
| Pod `status.phase`                             | 反映 init / main / wait 生命周期 |
| Pod annotation `workflows.argoproj.io/outputs` | 承载 outputs（legacy 兜底）      |
| `WorkflowTaskResult` CR                        | 承载 outputs（优先，非唯一）         |




### 1.2 同步流程

**流程说明**

1. Controller 创建任务 Pod，Pod 内依次运行 init → main → wait。
2. main 结束后，wait 向集群 API **upsert** `WorkflowTaskResult`，写入 outputs。
3. 若 TaskResult 写入因权限等原因失败，wait **fallback**：patch Pod annotation `workflows.argoproj.io/outputs`。
4. Controller 通过 informer 感知 Pod 或 TaskResult 变更。
5. `podReconciliation` 读取 Pod `status.phase`；`assessNodeStatus` **读取 Pod annotation** 中的 outputs。
6. 更新 `Workflow.Status.Nodes` 的 phase 与 outputs，Dashboard 回显完成。

**流程图**

```mermaid
sequenceDiagram
    participant C as workflow-controller
    participant P as 任务 Pod
    participant W as wait
    participant API as 集群 API

    C->>P: 创建 Pod
    P->>W: main 完成后 wait 启动
    W->>API: upsert WorkflowTaskResult
    alt TaskResult 成功
        API-->>C: informer 触发
    else TaskResult 失败 Forbidden
        W->>API: patch Pod annotation outputs
        API-->>C: Pod informer 触发
    end
    C->>C: podReconciliation：读 Pod phase
    C->>C: assessNodeStatus：读 Pod annotation outputs
    C->>C: 更新 Workflow 节点 phase / outputs
```





### 1.3 收敛要点

- `podReconciliation` **无** `taskResultIncomplete` 门控，Pod `Succeeded` 即可推进节点 phase。
- Controller **读取** Pod annotation 中的 outputs。
- 完成信号可自包含于 Pod（phase + annotation），**不强制依赖** TaskResult 闭环。

---



## 二、v3.7 状态同步机制



### 2.1 核心模型

v3.7（v3.6 起）移除 legacy pod patch 兜底，任务结果 **仅通过** `WorkflowTaskResult` **CR** 上报；Controller 不再读取 Pod annotation outputs。


| 信号来源                    | 作用                     |
| ----------------------- | ---------------------- |
| Pod `status.phase`      | 辅助判断容器生命周期             |
| `WorkflowTaskResult` CR | **唯一** outputs 与完成信号来源 |
| Pod annotation outputs  | 已废弃（Controller 不读）     |




### 2.2 同步流程

**流程说明**

1. Controller 创建任务 Pod；wait 启动后 **create** `WorkflowTaskResult`，label 置 `report-outputs-completed=false`，OwnerReference 指向**同集群** Workflow CR。
2. wait 等待 main 结束，收集 parameters / artifacts，**patch TaskResult** 写入 outputs。
3. wait 退出前 **patch label** 为 `report-outputs-completed=true`。
4. Controller 通过 TaskResult informer 触发 `taskResultReconciliation`：`MarkTaskResultComplete`，将 outputs 写入节点状态。
5. `podReconciliation` 在 TaskResult 已完成且 outputs 就绪后，将节点 phase 推进为 `Succeeded`。
6. Dashboard 回显完成。

**流程图**

```mermaid
sequenceDiagram
    participant C as workflow-controller
    participant P as 任务 Pod
    participant W as wait
    participant API as 集群 API

    C->>P: 创建 Pod
    W->>API: create TaskResult label=report-outputs-completed:false
    Note over W: OwnerReference → 同集群 Workflow
    W->>W: 等待 main 结束，收集 outputs
    W->>API: patch TaskResult outputs
    W->>API: patch label=report-outputs-completed:true
    API-->>C: TaskResult informer
    C->>C: MarkTaskResultComplete
    C->>C: 写入节点 outputs
    C->>C: podReconciliation 推进节点 Succeeded
```





### 2.3 收敛要点

- TaskResult 创建时 **OwnerReference 必须指向同集群 Workflow CR**。
- 节点初始化标记 `taskResultSynced`；`report-outputs-completed=true` 后 Controller 方视为结果已同步。
- 模板声明 `outputs` 时，**outputs 未写入节点前不推进 phase**，即使 Pod 已为 `Succeeded`。
- **无配置项**可恢复 v3.3.6 的 pod annotation 路径。

---



## 三、版本机制对比


| 维度                          | v3.3.6                         | v3.7                       |
| --------------------------- | ------------------------------ | -------------------------- |
| 结果上报主路径                     | TaskResult + Pod annotation 兜底 | 仅 TaskResult               |
| Controller 读 Pod annotation | 是                              | 否                          |
| Pod Succeeded 能否独立推进节点      | 基本可以                           | 不足（需 TaskResult + outputs） |
| TaskResult OwnerReference   | 建议同集群 Workflow                 | 强制同集群 Workflow             |
| 跨集群容忍度                      | 较高（annotation 可经 Admiralty 同步） | 低（TaskResult 不可跨集群传递）      |


---



## 四、跨集群场景下的断裂点（Admiralty）

Admiralty 将带 `multicluster.admiralty.io/elect` 注解的 Pod 拆分为 **源集群 proxy Pod** 与 **目标集群 delegate Pod**；init / main / wait 在 delegate 上执行，Controller 仅 watch 源集群 API。

### 4.1 同步流程（v3.7 + Admiralty）

**流程说明**

1. 源集群 Controller 创建 Pod，Admiralty 将其变为 proxy Pod，并在目标集群创建 delegate Pod。
2. delegate 上执行 init → main → wait；wait 向**目标集群 API** 尝试 create TaskResult，OwnerReference 指向的 Workflow CR **仅存在于源集群**。
3. TaskResult 创建失败；wait patch 报 `not found`；源、目标集群均无 TaskResult 实例。
4. Admiralty 将 delegate 的 Pod phase 同步至 proxy，但**不同步** TaskResult CR 或 v3.7 所需的 outputs。
5. 源集群 Controller 对 proxy 执行 `podReconciliation`：可见 Pod `Succeeded`，但节点 outputs 为空，phase 不推进。
6. Dashboard 节点停留在 Pending / Running。

**流程图**

```mermaid
sequenceDiagram
    participant C as workflow-controller<br/>(源集群)
    participant PROXY as proxy Pod<br/>(源集群)
    participant DEL as delegate Pod<br/>(目标集群)
    participant W as wait
    participant API as 目标集群 API

    C->>PROXY: 创建 Pod
    PROXY-->>DEL: Admiralty 创建 delegate
    DEL->>W: init / main / wait 执行
    W->>API: create WorkflowTaskResult
    Note over W,API: Workflow CR 不在目标集群 → 失败
    DEL-->>PROXY: 同步 Pod phase
    Note over PROXY,C: 不同步 TaskResult / outputs
    C->>PROXY: podReconciliation
    C->>C: outputs 缺失，节点不推进
```





### 4.2 环节对比


| 环节                 | v3.3.6                      | v3.7                             |
| ------------------ | --------------------------- | -------------------------------- |
| wait 执行位置          | 目标集群 delegate               | 目标集群 delegate                    |
| 结果写入 API           | 目标集群                        | 目标集群                             |
| Workflow CR 位置     | 源集群                         | 源集群                              |
| wait 上报方式          | TaskResult 或 Pod annotation | 仅 TaskResult                     |
| Admiralty 同步范围     | Pod phase / annotation      | Pod phase / annotation           |
| TaskResult 是否跨集群同步 | —                           | 否                                |
| 源集群是否产生 TaskResult | 否                           | 否                                |
| 状态回显               | annotation 经 proxy 回传，可收敛   | TaskResult 无法建立，outputs 缺失，节点不推进 |


**结论**：v3.7 要求 wait 与 Workflow CR 处于同一集群 API；Admiralty 将 wait 剥离至目标集群后该前提不成立，且反馈环不覆盖 `WorkflowTaskResult`，跨集群状态无法回显。

### 4.3 为何源、目标集群均无 WorkflowTaskResult 实例

跨集群任务执行时，源集群与目标集群均观察不到 `WorkflowTaskResult` 实例，是同一机制的两面：**写入方不在源集群，在目标集群又未能成功 create**。


| 集群   | 原因                              |
| ---- | ------------------------------- |
| 源集群  | `wait` 不在源集群执行，不向源集群 API 写入     |
| 目标集群 | `wait` 在此执行，但 create 未成功，对象从未落库 |




#### 源集群为何没有

Admiralty 跨集群将 Pod 拆分为源集群 **proxy**（占位）与目标集群 **delegate**（真实运行 init / main / wait）。`WorkflowTaskResult` 由 `wait` 容器通过 **Pod 所在集群的 in-cluster API** 创建；跨集群场景下 `wait` 仅运行于 delegate，**不会**向源集群 API 发起写入，故源集群无 TaskResult 实例属预期行为。

#### 目标集群为何没有

目标集群上 `wait` 确实尝试写入，但对象未成功创建。delegate Pod 的 `wait` 容器终止信息典型为：

```text
msg="failed to patch task result, see https://argo-workflows.readthedocs.io/en/latest/workflow-rbac/ attempt: 0" error="workflowtaskresults.argoproj.io \"build-from-job-8359fcfd-39bb-4a33-a8d9-f7c6a957a2c4-8fjlg-2075521994\" not found"
```



#### create 失败的原因

v3.7 创建 TaskResult 时设置 OwnerReference，指向环境变量中的 Workflow（name + uid 均来自源集群）：

```yaml
ownerReferences:
  - apiVersion: argoproj.io/v1alpha1
    kind: Workflow
    name: <ARGO_WORKFLOW_NAME>
    uid: <ARGO_WORKFLOW_UID>    # 源集群 Workflow UID
```

Workflow CR **仅存在于源集群**，目标集群不存在对应资源，OwnerReference 成为悬空引用，create 无法完成 v3.7 所要求的同集群闭环。


| 条件                | 本集群    | 跨集群 delegate |
| ----------------- | ------ | ------------ |
| wait 写入 API       | 任务所在集群 | 目标集群         |
| Workflow CR       | 同集群，存在 | 目标集群不存在      |
| create TaskResult | 成功     | 失败           |
| 集群内实例             | 有      | 无            |


> 若目标集群未安装 `workflowtaskresults.argoproj.io` CRD，create 将报 `no matches for kind` 或 `could not find the requested resource`；实测 delegate Pod 报 `"<name>" not found`，更符合 **CRD 已注册、create 未成功、patch 找不到对象** 的路径。目标集群 CRD 是否存在，应以 `kubectl get crd workflowtaskresults.argoproj.io` 核实。



#### 目标集群写入时序（失败路径）

1. `InitializeOutput`：create `WorkflowTaskResult`（OwnerReference → 源集群 Workflow）→ **create 失败**。
2. main 结束，wait 收集 outputs。
3. `ReportOutputs`：patch TaskResult → 实例不存在 → `not found`。
4. `FinalizeOutput`：patch `report-outputs-completed=true` → `not found`（常写入 termination message）。
5. 目标集群 etcd 中始终无 TaskResult 实例；Admiralty 不同步该 CR，源集群 Controller 亦无法 watch 到。



#### 与 v3.3.6 的差异


|                        | v3.3.6                        | v3.7                       |
| ---------------------- | ----------------------------- | -------------------------- |
| TaskResult create 失败时  | fallback patch Pod annotation | 无 fallback                 |
| Admiralty 可同步范围        | Pod annotation 可回传至 proxy     | Controller 不再读取 annotation |
| 是否依赖目标集群 TaskResult 实例 | 否（annotation 可兜底）             | 是（且须被源集群 Controller 感知）    |


---



## 五、总结


| 场景            | v3.3.6               | v3.7                       |
| ------------- | -------------------- | -------------------------- |
| 本集群           | 正常                   | 正常                         |
| Admiralty 跨集群 | 正常（依赖 annotation 兜底） | 异常（TaskResult 无法建立 / 无法回传） |


- **v3.3.6**：完成信号承载于 Pod（phase + annotation），与 Admiralty Pod 级同步兼容。
- **v3.7**：完成信号承载于 TaskResult，须与 Workflow CR 同集群闭环，与 Admiralty 跨集群模型不兼容。

升级至 v3.7 后若继续使用 Admiralty 跨集群调度，需在架构层打通「目标集群 wait → 源集群 TaskResult」通道；**无法通过 Argo 配置项单独解决**。

---



## 参考


| 文档 / 样例                                 | 说明                     |
| --------------------------------------- | ---------------------- |
| `yaml/local-workflowtaskresult-cr.yaml` | v3.7 本集群 TaskResult 样例 |
| `yaml/delegate-pod.yaml`                | 跨集群 delegate Pod 样例    |
| `context/2-Argon定向调度的实现.md`             | Admiralty 调度链路         |
| `output-9-默认值漂移与行为差异盘点.md`              | v3.6 移除 legacy 兜底（C8）  |


