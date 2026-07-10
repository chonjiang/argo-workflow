# Argon 氩云平台概览

> 参考来源：[Argon 官方文档](http://docs.argon.imgo.tv/)

---

## 一、平台定位

Argon（氩云）是芒果 TV 媒体云自研的**异构混合云算力平台**，专注于视频转码、视频处理、视频分析等通用计算处理任务的调度与执行。

平台核心价值：
- **算力抽象**：将底层海量异构算力资源（多云、多集群、GPU/CPU 混合）进行统一封装，用户无需感知底层资源差异。
- **自服务**：通过可视化工作流编辑器，业务方可以快速编排和部署自定义视频处理流程，无需具备云计算经验。
- **弹性伸缩**：任务隔离互不影响，混云部署，按算力需求自动弹性伸缩，按实际使用量计费。
- **商用能力市场**：内置丰富的经商业验证的视频处理能力（画质修复、超分、HDR、ROI 计算、格式转换等），可直接集成。

---

## 二、核心概念

| 概念 | 说明 |
|------|------|
| **任务（Job）** | 一次具体计算执行实例，有明确的输入参数和输出参数；所有任务均为异步执行 |
| **工作流（Workflow）** | 完成一项任务所需的一系列步骤的有向无环图（DAG）模板，由一个或多个工作流节点组成 |
| **工作流节点（Node）** | 工作流中的基本执行单元，从镜像实例化，每个节点运行一个或多个容器 |
| **镜像（Image）** | 工作流节点的抽象封装，包含输入参数、输出参数、执行命令及具体的 Docker 镜像 |
| **空间（Namespace）** | 平台中所有资源的逻辑归属单元 |
| **资源组（Group）** | 对资源进行隔离和划分的逻辑概念 |
| **资源配额（Quota）** | 每个资源组的 CPU、内存、存储等最大使用量上限 |
| **制品（Artifact）** | 任务完成后生成的最终目标成品文件 |
| **有向无环图（DAG）** | 描述工作步骤及其执行先后依赖关系的图结构，工作流本质即为 DAG |

---

## 三、基本使用

### 3.1 工作流设计

工作流设计遵循"**业务流程化抽象**"原则：
1. 将业务拆解为若干独立、职责单一的处理步骤（节点）；
2. 确定每个节点的输入参数、输出参数和配置参数；
3. 通过有向边建立节点间的参数绑定与依赖关系（DAG）；
4. 将节点参数与工作流整体输入/输出参数绑定，暴露给外部调用。

**设计原则**：
- 节点职责单一，提高可复用性；
- 节点应为无状态函数（相同输入永远得到相同输出）；
- 独立任务可并行化执行（MapReduce 模式）以提升吞吐。

### 3.2 任务类型

| 类型 | 说明 |
|------|------|
| 常规任务 | 创建后立即发起调度执行的普通异步任务 |
| 定时任务 | 按配置规则（一次或循环）在指定时机触发执行 |

### 3.3 任务生命周期

```
已创建 → 排队中 → 执行中 → 已结束（成功/失败）
                  ↓
               已中止（可恢复）
```

支持**暂停/恢复/终止/重新提交**等操作，支持任务回调主动通知外部系统。

### 3.4 并行处理（MapReduce 模式）

平台提供**分片器镜像**（Map）和**合并器镜像**（Reduce），支持将大型视频任务拆分为多个子任务并行执行，再合并结果，充分利用多节点算力。

### 3.5 工作流编辑器

基于 Web 的可视化拖拽式编排工具，主要功能：
- 插入/移动工作流节点
- 建立节点间参数绑定关系（连线即绑定）
- 设置工作流整体输入/输出参数
- 工作流校验（环检测、参数类型校验）
- 工作流版本管理与导入/导出

---

## 四、底层实现：基于 Argo Workflows SDK 的任务编排

### 4.1 整体架构关系

Argon 平台的工作流执行能力以 **Argo Workflows** 为底层引擎。Argon 作为上层业务平台，将用户通过可视化编辑器配置的工作流（DAG），通过 **Argo Workflows SDK** 转换为 Argo Workflow CRD 并提交到 Kubernetes 集群执行。

```
用户界面（可视化编辑器）
        ↓  工作流定义（DAG 节点/边/参数）
   Argon 后端服务
        ↓  Argo Workflows SDK 组装 & 提交
   Argo Workflows（K8s CRD）
        ↓  实际 Pod 调度执行
   Kubernetes 集群（工作节点）
```

### 4.2 Argon → Argo Workflow 映射

从 API 返回结构可以看到，Argon 平台的核心对象与 Argo Workflow 对象存在直接映射关系：

| Argon 概念 | Argo Workflows 对象 |
|------------|---------------------|
| 工作流（Workflow） | `argonWorkflow`（`spec.templates[]`） |
| 工作流节点（Node） | Argo Template（`container` 类型） |
| 任务（Job） | Argo Workflow 实例（`Workflow` CR） |
| 输入/输出参数 | Argo `inputs`/`outputs` 参数绑定 |
| 并行分支 | Argo DAG 并行步骤 |

通过工作流 API 返回的 `argonWorkflow` 字段，可以直接看到 Argo 层面生成的 Workflow spec 结构（包含 `templates`、`inputs`、`outputs` 等）。

### 4.3 工作流调度与执行

Argon 平台在提交 Argo Workflow 时，会根据业务需求在 Workflow/Pod 层面注入调度相关的配置：

- **工作集群选择**：任务创建时指定 `workCluster`，对应不同 Kubernetes 集群（含跨集群场景）；
- **任务优先级**：`priority` 字段映射到 Argo 的调度优先级，支持资源竞争时的优先级抢占；
- **重试策略**：配置最大重试次数和重试间隔，映射到 Argo 的 `retryStrategy`；
- **定时调度**：定时任务映射为 Argo `CronWorkflow`（按 cron 表达式触发）。

### 4.4 与 Admiralty 跨集群调度的集成

在多集群场景下，Argon 在组装 Argo Workflow 时会在 Pod 模板中注入 Admiralty 所需的调度注解，从而触发跨集群调度链路：

```yaml
# Argon 组装的 Workflow spec（关键片段）
spec:
  nodeSelector:
    argon-virtual-cluster/admiralty: admiralty-tencent-tke-material  # 定向调度标签
  podMetadata:
    annotations:
      multicluster.admiralty.io/elect: ""                            # 启用多集群调度
      multicluster.admiralty.io/use-constraints-from-spec-for-proxy-pod-scheduling: ""
```

Argo Workflows 将 Workflow 级别的 `nodeSelector` 和 `podMetadata` 自动继承到各子任务 Pod，Admiralty 的准入 Webhook 识别 `elect` 注解后，接管 Pod 的跨集群调度流程（详见 Admiralty 架构文档）。

---

## 五、平台价值总结

Argon 通过对 Argo Workflows 的 SDK 封装，将复杂的 Kubernetes 工作流编排对业务方完全屏蔽，提供了：
- **低门槛**的可视化工作流设计能力
- **标准化**的能力市场与参数接口
- **弹性**的多集群、异构算力调度能力
- **可观测**的任务全生命周期管理（日志、状态、制品追踪）

在媒体云平台中，Argon 是连接业务诉求与底层算力（含跨集群 GPU 资源）的核心枢纽，跨集群工作流调度（Admiralty）能力的接入，进一步扩展了 Argon 可调度的算力资源池边界。
