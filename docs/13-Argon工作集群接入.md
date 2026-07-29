# Argon 工作集群接入

接入一个工作集群，按以下三步完成。

---

## 1. 导出工作集群 kubeconfig 并创建 Secret

### 1.1 在工作集群导出

使用对该工作集群已有管理员权限的上下文（**不要**用 admiralty 用户）：

```bash
kubectl config view --minify --raw > workcluster.kubeconfig

# 自检
grep -E 'user:|current-context:' workcluster.kubeconfig   # 不应出现 admiralty
kubectl --kubeconfig=workcluster.kubeconfig auth can-i list workflows.argoproj.io -A
# 期望：yes
```

### 1.2 在 Argon 所在主集群创建 Secret

将 `workcluster.kubeconfig` 拷到可操作 **master** 的机器后：

```bash
kubectl -n argon create secret generic wc-<集群简称> \
  --from-file=config=workcluster.kubeconfig
```

约定：

- Secret 放在 master 的 `argon` 命名空间
- data key 必须为 `config`
- Secret **名**可自定，与下一步库表 `kube_config_secret.name` 保持一致即可

---



## 2. 写入数据库

表：`argon_work_clusters`。写入/更新一条完整记录，核心字段如下：


| 字段                   | 要求                               | 业务作用                                                                                                 |
| -------------------- | -------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `uid`                | 集群唯一 ID（UUID）；与 Secret 名无强制绑定    | Job/Cron 的 `workCluster`、以及 `BackendInfo.WorkCluster` 用的是 **UID**；多集群 Argo Registry 也按 UID 取 backend |
| `name`               | 集群名；须与下一步 `argoServers` 的 key 一致 | 可读标识；启动时 `argoServers` 的 key 经 Name→UID 映射建连；按名查询集群                                                  |
| `phase`              | `Running`                        | 仅 `Running` 可选为任务执行集群；创建 Job 时会校验                                                                    |
| `is_master`          | `0`                              | `1` 表示 Argon 本集群，走进程内 kube client；工作集群必须为 `0`，才走 Secret/kubeconfig 建连                                |
| `storage_class`      | 工作集群真实 StorageClass              | 在该集群创建业务 PVC / 卷时使用的默认存储类                                                                            |
| `kube_config`        | 本手册流程下 **置空**                    | kubeconfig **全文**；非空时建连优先用它（日志、Informer、Namespace/Volume 同步等）                                        |
| `kube_config_secret` | 指向步骤 1 的 Secret                  | kubeconfig 在 master 上的 **Secret 坐标**；仅当 `kube_config` 为空时才会去读                                        |




### `kube_config` 与 `kube_config_secret` 的关系

两者都是「连工作集群 K8s」的凭证来源，运行时二选一、有优先级：

```text
kube_config 非空  →  直接用全文建连（不读 Secret）
kube_config 为空  →  按 kube_config_secret 到 master 拉 Secret，用其 data[key] 建连
两者都空          →  建连失败
```

本手册采用：**只配** `kube_config_secret`，`kube_config` **置空**，凭证统一放在步骤 1 的 Secret 里维护。

`kube_config_secret` 示例（`name` 填步骤 1 创建的 Secret 名）：

```json
{"namespace":"argon","name":"wc-<集群简称>","key":"config"}
```

写入后确认：`phase=Running`，`kube_config` 为空，JSON 与 Secret 的 namespace/name/key 一致。

---



## 3. argon-server-configmap 多集群 Argo 地址

在原有 `master` 基础上增加工作集群条目，**key = 表字段** `name`：

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: argon-server-configmap
  namespace: argon
data:
  argoServers: |
    master:
      url: argo-server.argo.svc.cluster.local:2746
      secure: false
      insecureSkipVerify: true
    tencent-tke-material:                    # = argon_work_clusters.name
      url: <该工作集群 Argo Server gRPC 地址>:2746
      secure: false
      insecureSkipVerify: true
  # ... 其它原有配置项保持不变 ...
```

```bash
kubectl -n argon edit configmap argon-server-configmap
```

**必须重启 Argon**（`argoServers` 仅在启动时建连）：

```bash
kubectl -n argon rollout restart deploy/<argon-server-deployment名>
```

---



## 验收检查

1. Secret 存在且 `config` 为合法 kubeconfig
2. 库表 Running，`kube_config_secret` 与 Secret 一致
3. `argoServers` 含对应 `name`，Argon 已重启且启动无 Fatal
4. 向该工作集群提交 Job，确认可调度；日志等依赖 kube 建连的能力正常

