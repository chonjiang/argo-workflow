# Argo Workflows 新集群部署安装手册

> 适用场景：K8s 1.34 新集群、内网仅能访问 `hub.imgo.tv` 私有镜像仓库。  
> 目标版本：**v3.7.15**（与《升级版本评估建议》一致）。

---

## 一、部署组件清单


| 组件                  | 官方镜像                                           | 内网镜像（示例）                                                 | 用途                               |
| ------------------- | ---------------------------------------------- | -------------------------------------------------------- | -------------------------------- |
| workflow-controller | `quay.io/argoproj/workflow-controller:v3.7.15` | `hub.imgo.tv/argon/argoproj/workflow-controller:v3.7.15` | 工作流调度控制器                         |
| argo-server         | `quay.io/argoproj/argocli:v3.7.15`             | `hub.imgo.tv/argon/argoproj/argocli:v3.7.15`             | API / UI 服务                      |
| argoexec            | `quay.io/argoproj/argoexec:v3.7.15`            | `hub.imgo.tv/argon/argoproj/argoexec:v3.7.15`            | 任务 Pod 的 init/wait 执行器（**必须同步**） |


> `argoexec` 不在 `install.yaml` 的 Deployment 中，但每个 Workflow 任务 Pod 都会拉取，漏同步会导致任务无法启动。

---



## 二、部署步骤



### 步骤 1：下载官方安装清单（外网机器）

```bash
export ARGO_VERSION=v3.7.15

# 集群级安装清单（默认监听全集群 Namespace，适合 Argon 多业务空间场景）
curl -sLO "https://github.com/argoproj/argo-workflows/releases/download/${ARGO_VERSION}/install.yaml"
```

> 若仅需在 `argo` 命名空间内运行工作流，可改用 `namespace-install.yaml`；Argon 生产环境建议使用 `install.yaml`（集群级）。

---



### 步骤 2：同步镜像至内网仓库

在有外网访问权限的机器上执行：

```bash
export ARGO_VERSION=v3.7.15
export PRIVATE_REGISTRY=hub.imgo.tv/argon

IMAGES=(
  "quay.io/argoproj/workflow-controller:${ARGO_VERSION}"
  "quay.io/argoproj/argocli:${ARGO_VERSION}"
  "quay.io/argoproj/argoexec:${ARGO_VERSION}"
)

for img in "${IMAGES[@]}"; do
  name=$(echo "$img" | awk -F/ '{print $NF}')          # 如 workflow-controller:v3.7.15
  repo=$(echo "$name" | cut -d: -f1)                   # workflow-controller
  docker pull "$img"
  docker tag "$img" "${PRIVATE_REGISTRY}/argoproj/${repo}:${ARGO_VERSION}"
  docker push "${PRIVATE_REGISTRY}/argoproj/${repo}:${ARGO_VERSION}"
done
```

同步完成后，在集群节点上验证可拉取：

```bash
crictl pull hub.imgo.tv/argon/argoproj/workflow-controller:v3.7.15
```

---



### 步骤 3：修改安装清单

基于官方 `install.yaml` 做三处必要修改。

#### 3.1 替换 Controller / Server 镜像地址

```bash
sed -i '' "s|quay.io/argoproj/|hub.imgo.tv/argon/argoproj/|g" install.yaml
```

修改后应出现：

```yaml
image: hub.imgo.tv/argon/argoproj/argocli:v3.7.15
image: hub.imgo.tv/argon/argoproj/workflow-controller:v3.7.15
```



#### 3.2 配置 argoexec 执行器镜像

官方 `install.yaml` 中 `workflow-controller-configmap` 默认为空，需补充 `executor.image`，否则任务 Pod 仍会尝试从 `quay.io` 拉取：

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: workflow-controller-configmap
  namespace: argo
data:
  executor: |
    image: hub.imgo.tv/argon/argoproj/argoexec:v3.7.15
    imagePullPolicy: IfNotPresent
```



#### 3.3 配置镜像拉取凭证（如仓库需要认证）

在 `argo` 命名空间创建 Secret，并在 Controller / Server 的 Pod 模板中引用：

```bash
kubectl create namespace argo

kubectl create secret docker-registry argon-registry-secret \
  -n argo \
  --docker-server=hub.imgo.tv \
  --docker-username=<用户名> \
  --docker-password=<密码>
```

在 `install.yaml` 的 `workflow-controller` 和 `argo-server` Deployment 的 `spec.template.spec` 下添加：

```yaml
imagePullSecrets:
  - name: argon-registry-secret
```

> **业务命名空间**（Argon 提交 Workflow 的空间）也需配置同名 `imagePullSecrets`，否则任务 Pod 拉取 `argoexec` 会失败。

---



### 步骤 4：部署到集群

```bash
kubectl apply -n argo -f install.yaml
```

等待 Pod 就绪：

```bash
kubectl -n argo get pods -w
kubectl -n argo get deploy
```

预期输出： `workflow-controller` 和 `argo-server` 各 1 个 Pod 处于 `Running`。

---



### 步骤 5：生产必要配置



#### 5.1 归档数据库（建议同步完成）

Argon 任务量大时建议启用 PostgreSQL 归档，在 `workflow-controller-configmap` 中追加：

```yaml
persistence:
  archive: true
  archiveTTL: 30d
  postgresql:
    host: <pg-host>
    port: 5432
    database: argo
    tableName: argo_workflows
    userNameSecret:
      name: argo-postgres-config
      key: username
    passwordSecret:
      name: argo-postgres-config
      key: password
```

修改 ConfigMap 后重启 Controller：

```bash
kubectl -n argo rollout restart deployment/workflow-controller
```



#### 5.2 业务命名空间 RBAC

Argon 提交 Workflow 的业务命名空间需授予执行权限。为每个业务 Namespace 创建专用 ServiceAccount 并绑定角色（**勿使用 default**）：

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: argo-workflow
  namespace: <业务命名空间>
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: argo-workflow-role
  namespace: <业务命名空间>
rules:
  - apiGroups: [""]
    resources: ["pods", "pods/log"]
    verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
  - apiGroups: [""]
    resources: ["configmaps"]
    verbs: ["get", "watch", "list"]
  - apiGroups: [""]
    resources: ["secrets"]
    verbs: ["get"]
  - apiGroups: ["argoproj.io"]
    resources: ["workflowtaskresults"]
    verbs: ["create", "patch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: argo-workflow-binding
  namespace: <业务命名空间>
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: argo-workflow-role
subjects:
  - kind: ServiceAccount
    name: argo-workflow
    namespace: <业务命名空间>
```

Argon 组装 Workflow 时指定 `spec.serviceAccountName: argo-workflow`。

---



## 三、验证



### 3.1 组件健康检查

```bash
# Controller 健康
kubectl -n argo get pods -l app=workflow-controller

# Server 健康（HTTPS 自签证书）
kubectl -n argo port-forward svc/argo-server 2746:2746
# 浏览器访问 https://localhost:2746
```



### 3.2 提交测试 Workflow

```bash
# 安装 CLI（外网机器下载后分发至内网）
curl -sLO "https://github.com/argoproj/argo-workflows/releases/download/v3.7.15/argo-linux-amd64.gz"
gunzip argo-linux-amd64.gz && chmod +x argo-linux-amd64
mv argo-linux-amd64 /usr/local/bin/argo

# 提交 hello-world 示例
argo submit -n argo --watch \
  https://raw.githubusercontent.com/argoproj/argo-workflows/main/examples/hello-world.yaml
```

验证要点：

- Workflow 状态为 `Succeeded`
- 任务 Pod 的 init/wait 容器镜像为 `hub.imgo.tv/argon/argoproj/argoexec:v3.7.15`
- 无 `ImagePullBackOff` 事件

```bash
argo list -n argo
argo logs -n argo @latest
kubectl -n argo get events --sort-by='.lastTimestamp' | tail -20
```

---



## 四、回滚

```bash
kubectl delete -n argo -f install.yaml
# 或仅回滚 Deployment
kubectl -n argo rollout undo deployment/workflow-controller
kubectl -n argo rollout undo deployment/argo-server
```

> 删除 `install.yaml` 不会清除已创建的 Workflow CR 及任务 Pod，回滚前需先停止/清理在途任务。

---



## 五、检查清单


| 序号  | 检查项                                          | 状态  |
| --- | -------------------------------------------- | --- |
| 1   | 3 个镜像均已推送至 `hub.imgo.tv/argon/argoproj/`     | ☐   |
| 2   | `install.yaml` 中 Controller / Server 镜像已替换   | ☐   |
| 3   | ConfigMap 已配置 `executor.image` 指向内网 argoexec | ☐   |
| 4   | `argo` 命名空间及业务命名空间已配置 `imagePullSecrets`     | ☐   |
| 5   | 业务命名空间 RBAC 与 ServiceAccount 已就绪             | ☐   |
| 6   | hello-world 测试 Workflow 执行成功                 | ☐   |
| 7   | （可选）PostgreSQL 归档已配置并验证                      | ☐   |


