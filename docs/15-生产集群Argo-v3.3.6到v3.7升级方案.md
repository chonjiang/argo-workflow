# 生产集群 Argo Workflows v3.3.6 → v3.7 升级方案

> 目标版本：**v3.7.15**（`deploy/install.yaml`）  
> 场景：生产集群**原地升级**；Admiralty 已全部清理下线。  
> **现网勘察结论**：未配置 `persistence`、无 PG Secret、UI Archived Workflows 为空且提示未启用归档 → **无归档库，跳过 jsonb 迁移与 PG 备份。**  
> 关联：[`02-部署安装`](02-部署安装手册.md)、[`output-9-默认值漂移`](../output/output-9-默认值漂移与行为差异盘点.md)、[`output-4-SDK兼容性`](../output/output-4-sdk兼容性分析.md)、[`context/4-制品与归档`](../context/4-Argon制品库与归档存储配置现状.md)

---

## 1. 结论

**低峰窗口原地 `kubectl apply` 升级。不重建 Namespace，不删除 Workflow CR / 制品。**

| 项 | 要点 |
|----|------|
| 方式 | 复用现网 `argo` ns，一次升到 v3.7.15 |
| 数据 | Workflow CR 在 etcd；业务制品在 Storage 对象存储；**无 PG 归档**；正常 apply **不丢、不清空 CR** |
| CRD / 存量 CR | 与 Argon 主路径**兼容**；`apply` **不会**批量删除/重启业务 Workflow CR（见 §3） |
| 最大风险 | ① 新装清单覆盖/冲掉现网 ConfigMap ② 误执行 `kubectl delete -f` ③ 运行时语义变更（`When`/expression 等） |
| 清单 | **不可直接套用** `deploy/install.yaml`，须合并现网生产配置后再下发 |

---

## 2. 前置条件

- [ ] 三镜像已推内网：`workflow-controller` / `argocli` / **`argoexec`** 均为 `v3.7.15`
- [ ] 测试环境已升 3.7，Argon 回归通过（重点：`When`/expression、日志、制品）
- [ ] 业务 ns SA 具备 `workflowtaskresults` 的 create/patch/get/list/watch
- [ ] 升级清单已合并现网 ConfigMap（并行度等）；已清理 `containerRuntimeExecutor(s)`
- [ ] 清单已对齐：`POD_NAMES=v1`（controller + server）、`metricsConfig.secure: false`、内网 `executor.image`

---

## 3. CRD 兼容与存量 CR 生命周期

### 3.1 CRD / 旧 CR 字段会不会不兼容？

**结论：Argon 现网主路径在 3.3.6 → 3.7 下 CRD/存量 CR 兼容，不会因 schema 升级把老对象整批作废。**

| 点 | 说明 |
|----|------|
| API | 仍为 `argoproj.io/v1alpha1`，无换组换版本名 |
| 官方清单 CRD | `deploy/install.yaml` 中 Workflow 的 `spec`/`status` 带 `x-kubernetes-preserve-unknown-fields: true`，**宽松保留未知字段** |
| 3.7 删除的字段 | `spec.podPriority`、`template.priority`（整数）。Argon 用 `WorkflowSpec.Priority` 与注解 `argon.imgo.tv/podPriority`，**不是**被删字段 |
| 仅弃用、3.7 仍可用 | 单值 `mutex`/`semaphore`、Cron `schedule`（Argon 仍写 `Spec.Schedule`）→ **3.7 可跑**；硬断在 **v4.0** |
| 更该测的 | 多数不是「存不下」，而是**语义变了**：`When` 跳过节点 outputs、expression 为 `nil`（CR 仍合法，运行可能从卡住变失败） |

`apply` 更新的是 **CRD 定义 + 控制面**，不是业务 ns 里的 Workflow 实例。

### 3.2 会不会清空 / 自动删掉 / 「重启」CR？

**结论：正常 `kubectl apply -f <升级清单>` 不会清空或批量删除业务 Workflow CR，也不会把 CR 当成新对象重建。**

| 动作 | 存量 Workflow / CronWorkflow / Template | 任务 Pod |
|------|------------------------------------------|----------|
| `apply` 升级清单（CRD/RBAC/CM/Deploy） | **保留**。清单**不含**业务 WF 实例 | 已在跑的 Pod **继续跑**（不随 Controller 滚动重建） |
| Controller / Server 滚动重启 | CR **仍在 etcd**；新 Controller List/Watch 后继续 reconcile | 主容器不受 Controller 重启影响；状态随后补齐 |
| `kubectl delete -f install.yaml` | 默认**也不删**业务 WF（不在清单内），但会拆控制面 → **禁止**当回滚 | 可能失去调度/收敛 |
| 升级后的 TTL / PodGC | **不会**因升级本身批量删 CR；仍按各 WF 已有 `ttlStrategy`/`podGC` 到期清理（Argon 提交时写入 TTL，属原有行为） | 按原 PodGC 回收已结束任务 Pod |

补充：

- **「重启」**：重启的是 `workflow-controller` / `argo-server` Pod，不是业务 CR，也不是把 Running 任务整单重提。
- **在途**：切换瞬间可能短暂不推进，Controller Ready 后一般继续；极少数需人工 Retry。仍建议低峰、尽量先清空 Running。
- **已过 TTL 的已结束 CR**：升不升级都会按 TTL 删；现网无 Argo 归档，删后集群侧不可从 Archived 找回（Argon Job 库 / `workflowRepository` 另计）。

### 3.3 建议自证（测试集群）

```bash
kubectl get wf <name> -n <ns> -o yaml > sample-wf.yaml
kubectl apply --server-side --dry-run=server -f sample-wf.yaml

# 升级窗口前后对比（应无异常大落差）
kubectl get wf -A --no-headers | wc -l
```

再验：在途能否跑完；Argon 新提交 DAG / `When` / 制品 / Cron。

---

## 4. 数据保全

| 数据 | 位置 | 做法 |
|------|------|------|
| Workflow CR | etcd | 正常 apply **保留**；禁止用 delete 清单卸装当回滚 |
| 归档库 | — | **现网未启用，无需处理** |
| 业务制品 | Storage → 对象存储 | 与 Argo CM 无关；见 context/4 |
| Status 快照 | Argon `workflowRepository` | 按需备份 |
| Argo 控制面 | 见 §5.1（含 ClusterRole 等） | 窗口前按清单对齐备份；用**合并后**升级清单 apply |

---

## 5. 升级前准备

### 5.1 `install.yaml` 资源清单与备份范围

当前 `deploy/install.yaml` 共 **24** 个对象（**不含**业务 Workflow CR、**不含** Secret）：

| 作用域 | Kind | 数量 | 对象名 |
|--------|------|------|--------|
| 集群 | CustomResourceDefinition | 8 | `clusterworkflowtemplates` / `cronworkflows` / `workflowartifactgctasks` / `workfloweventbindings` / `workflows` / `workflowtaskresults` / `workflowtasksets` / `workflowtemplates`（均 `.argoproj.io`） |
| 集群 | ClusterRole | 5 | `argo-cluster-role`、`argo-server-cluster-role`、`argo-aggregate-to-admin/edit/view` |
| 集群 | ClusterRoleBinding | 2 | `argo-binding`、`argo-server-binding` |
| 集群 | PriorityClass | 1 | `workflow-controller` |
| `argo` ns | ServiceAccount | 2 | `argo`、`argo-server` |
| `argo` ns | Role / RoleBinding | 1+1 | `argo-role`、`argo-binding` |
| `argo` ns | ConfigMap | 1 | `workflow-controller-configmap` |
| `argo` ns | Service | 1 | `argo-server` |
| `argo` ns | Deployment | 2 | `workflow-controller`、`argo-server` |

相对旧版 5.1 仅备份 namespaced 资源，**缺口**主要是：ClusterRole、ClusterRoleBinding、PriorityClass、CRD。其中 RBAC/Deploy/CM 是一键回滚控制面所必需；CRD 建议导出备查，但回滚时**默认不降级 CRD**（见 §8）。

```bash
BACKUP_DIR=backup-argo-$(date +%F)
mkdir -p "$BACKUP_DIR"

# ① argo 命名空间内（含清单对象 + 现网 Secret，如镜像拉取凭证）
kubectl -n argo get \
  deploy,cm,secret,svc,sa,role,rolebinding \
  -o yaml > "$BACKUP_DIR/01-argo-namespaced.yaml"

# ② 集群级 RBAC / PriorityClass（与 install.yaml 对齐，回滚控制面必用）
kubectl get \
  clusterrole argo-cluster-role argo-server-cluster-role \
    argo-aggregate-to-admin argo-aggregate-to-edit argo-aggregate-to-view \
  clusterrolebinding argo-binding argo-server-binding \
  priorityclass workflow-controller \
  -o yaml > "$BACKUP_DIR/02-argo-cluster.yaml"

# ③ CRD（归档备查；回滚默认不 apply，见 §8）
kubectl get crd \
  clusterworkflowtemplates.argoproj.io \
  cronworkflows.argoproj.io \
  workflowartifactgctasks.argoproj.io \
  workfloweventbindings.argoproj.io \
  workflows.argoproj.io \
  workflowtaskresults.argoproj.io \
  workflowtasksets.argoproj.io \
  workflowtemplates.argoproj.io \
  -o yaml > "$BACKUP_DIR/03-argo-crd.yaml"

# 勘察
kubectl -n argo get deploy
kubectl -n argo get cm workflow-controller-configmap -o yaml
kubectl get wf -A | grep -c Running || true
```

回滚一键复原控制面（**不含 CRD 降级**）：

```bash
kubectl apply -f "$BACKUP_DIR/02-argo-cluster.yaml"
kubectl apply -f "$BACKUP_DIR/01-argo-namespaced.yaml"
```

### 5.2 制作生产升级清单

以 `deploy/install.yaml` 为骨架，合并现网 ConfigMap：

- **必须保留**：现网已有项（并行度等）；现网无 `persistence`，不必强行加入
- **必须对齐**：`executor.image` → 内网 `argoexec:v3.7.15`；`metricsConfig.secure: false`；`POD_NAMES=v1`
- **必须删除**：`containerRuntimeExecutor(s)`
- **不要加**：未经验证的 `mainContainer.securityContext`
- **按需跳过覆盖**：现网定制过的 `Service` / `PriorityClass` 可从升级清单剔除（先 diff）
- 产出：`deploy/install-prod-upgrade-v3.7.15.yaml`

---

## 6. 升级窗口

建议低峰预留 **1～2h**；暂停 Cron / 新建任务；优先等 Running 清空。

```bash
kubectl apply -f deploy/install-prod-upgrade-v3.7.15.yaml --dry-run=server
kubectl apply -f deploy/install-prod-upgrade-v3.7.15.yaml

kubectl -n argo get cm workflow-controller-configmap -o yaml
kubectl -n argo rollout status deploy/workflow-controller --timeout=10m
kubectl -n argo rollout status deploy/argo-server --timeout=5m
kubectl -n argo logs deploy/workflow-controller --tail=200

kubectl get wf -A --no-headers | wc -l
```

---

## 7. 验收

| 项 | 预期 |
|----|------|
| 镜像 | controller/server/argoexec 均为 v3.7.15，Running |
| 配置 | `POD_NAMES=v1`；新 WF 注解 `pod-name-format=v1` |
| 存量 CR | 升级前后数量无明显异常丢失；在途可继续或可 Retry |
| Argon | DAG/状态/日志/制品正常；`When` 跳过节点无异常失败 |
| 监控 | Metrics 可抓取；看板按需更新指标名（见 output-9） |

---

## 8. 回滚

| 情况 | 动作 |
|------|------|
| 组件 / RBAC / CM 异常 | `apply` §5.1 的 `02-argo-cluster.yaml` + `01-argo-namespaced.yaml` |
| CRD 已升到 3.7 | **默认不回滚 CRD**（`03-argo-crd.yaml` 仅归档）；优先前向修复。确需降级须单独评估 |
| 禁止 | `kubectl delete -f install.yaml` |

```bash
BACKUP_DIR=backup-argo-YYYY-MM-DD
kubectl apply -f "$BACKUP_DIR/02-argo-cluster.yaml"
kubectl apply -f "$BACKUP_DIR/01-argo-namespaced.yaml"
kubectl -n argo rollout status deploy/workflow-controller
kubectl -n argo rollout status deploy/argo-server
```

---

## 9. 检查清单

**前：** 镜像就绪 · §5.1 三类备份齐全 · CM 已合并 · 无旧 executor · RBAC OK · 测试回归通过  

**中：** 冻结 · dry-run · apply · 配置未丢 · Pod Ready · 存量 WF 数量正常 · 冒烟通过  

**后：** Argon 主路径正常 · 观察 24h 错误率
