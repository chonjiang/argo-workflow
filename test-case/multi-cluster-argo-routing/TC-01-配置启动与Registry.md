# TC-01 配置启动与 Registry

| 项 | 内容 |
|----|------|
| 优先级 | **P0 阻断** |
| 对应能力 | R1 / R2 / R3 |
| 预计 | 15 min |

## 目的

确认 `argoServers` 强制生效、含 `master` 可启动，缺配置则 Fatal；工作集群条目按 Name 建连成功。

## 前置

- 可改测试环境 ConfigMap 并重启 Argon
- DB 中已有 `name=master` 的 WorkCluster；若测工作集群建连，另有对应 Running 记录

## 用例

### 1.1 合法配置可启动（必过）

**步骤**

1. ConfigMap 配置至少：

```yaml
argoServers: |
  master:
    url: <master-argo-server>:2746
    secure: false
    insecureSkipVerify: true
```

2. 重启 Argon，等待 Ready。
3. 查启动日志。

**期望**

- Pod Running，无 `Fatal` / `argoServers configuration is required`
- 日志无 Registry 建连失败；可正常登录/调 API

### 1.2 缺少 master / 整段缺失 → Fatal（必过）

**步骤**

1. 临时去掉 `argoServers` 或去掉其中 `master` 键，重启。
2. 观察启动结果。
3. **立刻恢复合法配置并重启**，确认环境拉回。

**期望**

- 进程退出或 CrashLoop；日志含 `argoServers` / `master` 相关 Fatal
- 恢复后可正常启动（回滚验证）

### 1.3 工作集群条目建连（直投环境必过；仅 master 灰度可记 N/A）

> **先分清两套凭证**（不要混测）：
>
> | 配置 | 用途 | 配错时的代码行为 |
> |------|------|------------------|
> | ConfigMap `argoServers.<WC_NAME>.url` | Registry 连该集群 **Argo gRPC** | `NewArgoBackend` 失败 → **整个 Argon 启动 Fatal**（与 master 同等严格） |
> | DB WorkCluster 的 kubeconfig / Secret | Informer、Pod/日志等 **K8s API** | `GetWorkClusterRestConfig` 失败 → **仅该集群 Informer skip**，Argon 仍可启动 |

#### 1.3a 正常建连（必过）

**步骤**

1. 确认 DB 中 `<WC_NAME>` 为 `Running`，kubeconfig/Secret 正确。
2. ConfigMap `argoServers` 增加条目（key = DB `name`）：

```yaml
argoServers: |
  master:
    url: <master-argo>:2746
    secure: false
    insecureSkipVerify: true
  <WC_NAME>:
    url: <work-cluster-argo>:2746   # 该工作集群真实 Argo Server
    secure: false
    insecureSkipVerify: true
```

3. 重启 Argon，等待 Ready。
4. 查日志：

```bash
kubectl -n argon logs deploy/<argon-server> --tail=300 | grep -iE 'registered argo backend|Informer|skip|Fatal'
```

**期望**

- 启动成功；出现 `registered argo backend`（含该 `workClusterName` / UID / url）
- **无**该集群的 `Failed to get rest.Config ... Informer, skip`
- 无 Fatal

#### 1.3b（可选）故意配错 kubeconfig → Informer skip

**含义**：只破坏「连工作集群 K8s」的凭证，**不要**改 `argoServers` 的 url（否则会变成整进程 Fatal，测的是另一件事，见 1.3c）。

**步骤**

1. **备份**当前可用配置（Secret YAML 或库表 `kube_config` / `kube_config_secret`）。
2. 任选一种「明显错误」方式（测完必须恢复）：
   - **方式 A（推荐）**：改 master 上对应 Secret 的 `data.config`，例如把 `server:` 改成不可达地址 `https://127.0.0.1:6443`，或删掉/改坏 token、CA。
   - **方式 B**：库表 `kube_config` 写成非法 YAML / 空对象，且 `kube_config_secret` 也指错（确保运行时读不到合法 kubeconfig）。
3. 重启 Argon。
4. 查日志中该 `workCluster` UID 是否出现：

```text
Failed to get rest.Config for work cluster Workflow Informer, skip
# 或
Failed to create workflow clientset for work cluster, skip
```

5. 确认 Argon Pod 仍为 Running（进程未因 Informer 失败而退出）。
6. **恢复**正确 kubeconfig/Secret，再重启，确认 Informer 不再 skip（回到 1.3a）。

**期望**

- Argon **仍能启动**（与 Registry 失败不同）
- 该工作集群 Informer **被 skip**，日志带 UID + err；**不得**把该集群的状态同步默默改走 master
- master 任务创建/状态仍正常（对照）

> 说明：此时若 `argoServers` 仍正确，Registry 里该集群 Argo 可能仍注册成功；缺的是 **K8s Informer/状态同步**。完整直投联调以 1.3a 为准。

#### 1.3c（可选）故意配错 argoServers.url → 启动 Fatal

**步骤**

1. 将 `<WC_NAME>` 的 `url` 改成不可达地址（如 `127.0.0.1:2799`），kubeconfig 保持正确。
2. 重启 Argon。
3. 观察 CrashLoop / Fatal 日志含 `failed to connect argo server for workCluster`。
4. **立刻改回正确 url 并重启**。

**期望**

- 整进程启动失败（Fail-fast，无半残 Registry）
- 恢复后可正常启动

## 通过标准

- 1.1、1.2 通过
- 直投联调时 **1.3a** 通过；1.3b / 1.3c 为负向加固，时间不够可记「未测」并说明
- 仅 master 灰度：1.3 整节标 N/A 与原因
