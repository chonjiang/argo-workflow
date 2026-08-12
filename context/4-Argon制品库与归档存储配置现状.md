# 制品库与归档存储配置现状

> 适用：Argon + Argo Workflows（现网 master 为 v3.3.6，目标 v3.7）  
> 用途：厘清「业务制品 / Workflow 状态归档 / Argo 归档库」三套存储，避免升级与排障时混淆。

---

## 1. 结论

| 存储 | 是否在用 | 配置位置 | 说明 |
|------|----------|----------|------|
| **业务制品**（任务入/出文件） | ✅ | DB `Storage` + Job 参数 | Builder 把完整 S3 写入 Workflow Artifact，**不依赖** Argo/Argon CM 的 `artifactRepository` |
| **Workflow.Status 快照** | ✅ | Argon CM `workflowRepository` | Argon Server 写入对象存储桶 `argon-workflows` |
| **Argo Workflow 归档库**（PG/MySQL） | ❌ 现网未启用 | Argo CM `persistence` | 现网无该配置、无 DB Secret、UI Archived 为空 |
| **Argon CM `artifactRepository`** | ❌ 死配置 | Argon CM | 可解析进 Config，业务代码**零引用** |
| **Argon CM `persistence`（MySQL）** | ✅（平台库） | Argon CM | **Argon 自身业务库**，不是 Argo Workflow 归档 |

**现网 Argo `workflow-controller-configmap` 无 `artifactRepository`、无 `persistence`：对 Argon 业务制品路径无影响，属预期。**

---

## 2. 三套存储对照

```text
┌─────────────────────────────────────────────────────────────┐
│  Job 入/出文件（业务制品）                                    │
│  Storage(DB) → Builder 注入 templates.*.artifacts.s3         │
│  → Argo executor 用业务 ns Secret 读写对象存储                │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│  Workflow.Status 快照（给 Argon 详情/回查）                   │
│  Argon CM workflowRepository → MinIO 桶 argon-workflows      │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│  Argo 官方归档（UI Archived Workflows / persistence）         │
│  现网未配置 → 不落 PG/MySQL；历史 WF 仅存 etcd（可被 TTL 清） │
└─────────────────────────────────────────────────────────────┘
```

---

## 3. 业务制品路径（主路径）

### 3.1 配置来源

- 模型：`Storage`（`pkg/apis/core/v1alpha1/storage_types.go`）
- 字段要点：`endpoint` / `secure` / `bucketName` / `storageSecret` / `workCluster` …
- Job 参数：`Parameter.Storage` 指向 Storage UID
- 凭证：Argon 在业务 ns（及工作集群 backend ns）创建 K8s Secret（AccessKey / SecretKey）

### 3.2 注入方式

`server/backends/argo_workflow_builder.go`：

1. `parseJobParameter` → 若 `param.Storage != ""`
2. `parseJobStorageParameter`：按 Storage 组装 **完整** `S3Artifact`（Endpoint、Bucket、Key、AccessKeySecret、SecretKeySecret）
3. 按 Anchor 写入对应模板：
   - 输出 → `templates[].outputs.artifacts`
   - 输入 → `templates[].inputs.artifacts`
4. 参数 Value 改为本地路径：`/tmp/artifacts/<storageUID>/<key>`

URL 类型输入走 `parseURLParameter` → `HTTPArtifact`。

**不写** `spec.artifactRepositoryRef`、`spec.archiveLocation`。

### 3.3 与 Argo 全局默认仓的关系

Argo 对「已写全 location 的 Artifact」**不读** Controller CM 的全局 `artifactRepository`。  
故集群未配默认仓时，Argon Storage 制品仍可正常读写。

无兜底：未带 Storage、又依赖默认仓的原生能力（如仅靠全局仓的 `archiveLogs`）会失败——现网主路径不依赖此能力。

---

## 4. Workflow.Status 对象存储（`workflowRepository`）

| 项 | 说明 |
|----|------|
| 配置 | Argon CM `workflowRepository`（endpoint / accessKey / secretKey …） |
| 启动 | `server/apiserver/argonserver.go` 必填；桶名 `argon-workflows` |
| 写入 | Job 结束后序列化 **Workflow.Status** 上传 |
| 读取 | Job 详情等场景从桶回读 |
| 实现 | `server/common/minio.go` |

与业务制品桶通常**不是**同一用途；升级/备份时按需单独评估该桶。

---

## 5. 死配置与易混项

### 5.1 Argon CM `artifactRepository`

- 样例见 `manifests/argon/argon-in-k8s.yaml`
- 结构仿 Argo 官方默认仓（含 `archiveLogs`、`s3` 等）
- 全仓仅类型定义 + `IsArchiveLogs()` 单测，**运行时无人读取**
- **不能**当作业务制品或 Argo 默认仓的兜底

### 5.2 Argon CM `persistence` vs Argo CM `persistence`

| | Argon CM `persistence` | Argo CM `persistence` |
|--|------------------------|------------------------|
| 用途 | Argon 平台 DB（样例为 MySQL）等 | Argo Workflow 归档到 PG/MySQL |
| 现网 | 平台侧使用 | **未配置** |
| 升级影响 | 与 Argo 组件升级无直接关系 | 若日后开启才需考虑 jsonb 等迁移 |

### 5.3 如何确认 Argo 是否开了归档

1. `kubectl -n argo get cm workflow-controller-configmap` → 有无 `persistence`
2. 有无 PG/MySQL 类 Secret
3. UI **Archived Workflows**：现网为空，且提示须在配置中启用 archiving

三项均否定 → **未启用 Argo 归档库**。

---

## 6. 关键代码与配置

| 路径 | 作用 |
|------|------|
| `config/config.go` | `ArtifactRepository`（未用）、`WorkflowRepository`（在用） |
| `manifests/argon/argon-in-k8s.yaml` | CM 样例 |
| `server/backends/argo_workflow_builder.go` | 制品注入核心 |
| `pkg/apis/core/v1alpha1/storage_types.go` | Storage 模型 |
| `server/common/minio.go` / `constant.go` | Status 归档桶读写 |
| `server/common/k8s.go`、`server/controller/storage/*` | Storage 凭证 Secret |

---

## 7. 运维备忘（升级 / 备份）

- **不必**因「Argo CM 无 artifactRepository」去补全局默认仓（除非要开 archiveLogs 等原生能力）。
- **不必**为现网 Argo 做 PG jsonb / 归档库备份。
- 制品相关保全重点：
  1. 各业务 **Storage** 对应对象存储与 Secret  
  2. （可选）`workflowRepository` 桶中的 Status 快照  
  3. etcd 中仍存在的 Workflow CR  
- Argon CM 中的 `artifactRepository` 可忽略或后续清理，避免误导。

---

## 8. 一句话

**业务文件走 Storage 内嵌 S3；Status 快照走 workflowRepository；Argo 官方归档现网未开；Argon CM 的 artifactRepository 是遗留无效项。**
