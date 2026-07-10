# Argo Workflows 版本梳理小结（v3.3.6 之后）

> 现网版本：v3.3.6（2022 年发布，2023-10 EOL）。以下按官方大版本梳理 v3.4 ~ 最新版（v4.0）的核心更新，仅保留对生产部署有决策价值的重点内容。

## 版本时间线与维护状态

| 版本 | 发布时间 | 维护状态（截至 2026-07） | Kubernetes 测试版本 |
|---|---|---|---|
| v3.3 | 2022 年 | 已 EOL（2023-10） | 1.21～1.24 |
| v3.4 | 2022-09 | 已 EOL | 1.21～1.25 |
| v3.5 | 2023-08 | 已 EOL | ~1.26～1.28 |
| v3.6 | 2024 年 | **已 EOL（2026-02-04）** | ~1.29～1.31 |
| v3.7 | 2025-07-23 | **活跃维护中**（最新 3.7.15，2026-06-10） | 1.31.9 / 1.33.1 |
| v4.0 | 2026-02-04 | **活跃维护中**（最新 4.0.6，2026-06-10） | 1.34（社区已验证） |

官方长期只保证最近两个大版本处于活跃支持期，当前即 **v3.7 与 v4.0**。

---

## v3.4（2022-09）—— Emissary 执行器统一

- **执行器收敛**：移除 Docker / PNS / K8sAPI / Kubelet 等旧执行器，**Emissary 成为唯一执行器**（若老集群自定义过 `containerRuntimeExecutor`，升级时必须清理相关配置）。
- **归档性能**：为归档 Workflow 表新增数据库索引，列表查询提速（但大表升级耗时会变长）。
- **制品能力增强**：UI 内置制品可视化、S3/GCS/Azure 制品自动垃圾回收、新增 Azure Blob 存储支持。
- **归档体验**：归档 Workflow 支持在 UI/CLI 直接重试与重新提交，历史链接自动重定向。
- **强校验**：Controller 配置错误时启动即报错，不再静默忽略。

## v3.5（2023-08）—— 统一列表 API

- **Workflow 列表统一**：UI/API 合并「实时」与「已归档」Workflow 列表（`/api/v1/workflows`），去除独立归档页面。
- **CLI 增强**：`argo delete` 支持 `--query-chunk-size`；`argo cron list` 支持 `--selector` 标签过滤；`argo retry` 支持对成功工作流按 `--node-field-selector` 重试。
- **可观测性**：Metrics/Telemetry 支持 TLS（默认开启）。
- **无重大 Breaking Change**，是历史上最平滑的一次升级。

## v3.6（2024，已 EOL 2026-02）—— 并发治理与可观测性跃升

- **并行 Pod 删除**：大幅提升任务结束后 Pod 回收效率，缩短资源释放与下游排队时间（对应背景文档中「GPU Pending 排队」痛点）。
- **大 Workflow 模板解析加速**：优化模板展开/校验性能。
- **并发原语升级**：`mutex` / `semaphore` 从单值改为**列表**形式（`mutexes` / `semaphores`），支持多重并发治理；单值字段被**标记为弃用**（4.0 中彻底移除）。
- **可观测性**：原生支持 **OpenTelemetry** 指标导出（GRPC 协议），新增/重命名多项 Controller 指标。
- **归档存储优化**：PostgreSQL 归档列自动由 `json` 迁移为 `jsonb`，大幅提升查询性能（对应「归档与查询能力不足」痛点）。
- **其他弃用**：Python SDK 弃用（建议迁移至 Hera）；`schedule`（CronWorkflow 单值）、`podPriority` 弃用。
- **该版本已于 2026-02-04 停止维护**，不建议作为新部署目标。

## v3.7（2025-07，活跃维护）—— 并发扩展与安全加固

- **多 Controller 分布式锁**：`semaphore`/`mutex` 支持跨多个 Controller 实例的分布式协同，为高可用/多副本 Controller 部署铺路。
- **动态命名空间并行度**：按 Namespace 动态调整并行度上限，精细化资源治理。
- **安全加固**：`argoexec` 镜像支持**非 root** 运行，符合更严格的 Pod 安全基线（PSA/PSS）。
- **性能优化**：Semaphore 限额查询缓存、Kubernetes Informer 缓存粒度可配置。
- **易用性**：提交前预览 Workflow、按创建/结束时间过滤、Markdown 标题描述、CronWorkflow 支持 Backfill 补录。
- **持续安全修复**：作为当前活跃分支，持续获得 CVE 补丁（最新 3.7.15）。
- **兼容性**：仍兼容 `mutex`/`semaphore`/`schedule` 单值字段（仅弃用未移除），对老工作流迁移更友好。

## v4.0（2026-02-04，最新大版本）—— 破坏性清理与协议现代化

- **移除弃用字段**：`schedule`（CronWorkflow 单值）、`mutex`、`semaphore`（单值）、`podPriority` **彻底移除**，仅保留复数形式；提供 `argo convert` CLI 命令一键转换旧格式。
- **Python SDK 移除**：需迁移至 Hera（若 Argon 未使用 Python SDK 无影响）。
- **CRD 全量校验**：官方 manifest 默认使用带完整校验信息的 CRD，可配合 Kubernetes Validating Admission Policy。
- **日志体系重构**：日志级别精简为 `debug/info/warn/error`，结构化日志改造。
- **Go API 变更**：仅影响直接引用 Argo Go 库进行二次开发的场景（函数签名新增 `context` 参数），通过 REST/gRPC API 集成不受影响。
- **成熟度**：发布仅约 5 个月（截至 2026-07），社区/生态（如 Kubeflow Pipelines）验证了与 K8s 1.34 的兼容性，但相较 3.7 缺少长期生产验证周期。

---

## 小结

| 关注点 | 引入版本 |
|---|---|
| Emissary 统一执行器 | v3.4 |
| 统一 Workflow 列表 API | v3.5 |
| 并行 Pod 删除 / 归档 jsonb / OpenTelemetry | v3.6 |
| 多 Controller 并发锁 / 动态并行度 / 非root执行 | v3.7 |
| 弃用字段彻底移除 / CRD 全量校验 / 日志重构 | v4.0 |

背景文档中列出的性能瓶颈（Pod 回收慢、归档查询慢、可观测性弱）对应的核心修复集中在 **v3.6**，并在 **v3.7** 得到延续增强；v3.4/v3.5 是走向这些能力的必要过渡（执行器与 API 统一），v4.0 则是一次面向未来的清理式大版本升级。
