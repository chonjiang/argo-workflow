# workflow-controller-configmap 配置说明

> 适用版本：**v3.7.x**（标注 `(v3.x+)` 的字段表示从该版本起支持）

---

## 全量配置字段说明

### 一、控制器基础设置

```yaml
data:
  # ── 实例隔离 ──────────────────────────────────────────────────────────────
  # 多 Controller 共存于同一集群时，通过此 ID 隔离各自监听的 Workflow/Pod 事件。
  # 提交 Workflow 时需携带对应标签 workflows.argoproj.io/controller-instanceid。
  # 生产单 Controller 场景可不配置。
  instanceID: my-ci-controller

  # ── 监听范围 ──────────────────────────────────────────────────────────────
  # 将 Controller 的监听范围限定到指定命名空间（命名空间级安装时使用）。
  # 集群级安装（默认）不需要配置，Controller 会监听全部命名空间。
  namespace: my-namespace
```

---



### 二、并行度与限流

```yaml
data:
  # ── 全局并行度 ────────────────────────────────────────────────────────────
  # 集群级别同时执行的最大 Workflow 数量。超出后新 Workflow 进入排队。
  # 修改后需重启 Controller 生效。
  parallelism: "50"

  # ── 命名空间级并行度 ──────────────────────────────────────────────────────
  # 单个命名空间内同时运行的最大 Workflow 数量。
  # 多租户集群中防止某个命名空间占满调度资源。
  # 修改后需重启 Controller 生效。
  # ★ Argon 生产当前值：20
  namespaceParallelism: '20'

  # ── Pod 创建速率限制 ──────────────────────────────────────────────────────
  # 全局 Pod 创建频率上限，防止大型 Workflow 瞬时淹没 kube-apiserver。
  # limit：每秒稳定创建速率；burst：允许的瞬时突发上限。
  resourceRateLimit: |
    limit: 10
    burst: 25
```

---



### 三、执行器（Executor / argoexec）

```yaml
data:
  # ── argoexec 容器配置 ─────────────────────────────────────────────────────
  # 控制每个 Workflow 任务 Pod 中 init/wait 容器（argoexec）的行为。
  # (v3.4+) 推荐在此配置 image，替代旧版 --executor-image CLI 参数。
  # ★ Argon 生产当前值：内网镜像 + 资源限制
  executor: |
    # argoexec 镜像地址，内网部署必须指向私有仓库
    image: hub.imgo.tv/argon/argoproj/argoexec:v3.7.15
    # 镜像拉取策略，IfNotPresent 避免重复拉取
    imagePullPolicy: IfNotPresent
    # argoexec 的资源限制（不影响业务容器，仅约束 init/wait 容器）
    resources:
      requests:
        cpu: 100m
        memory: 64Mi
      limits:
        cpu: 500m
        memory: 512Mi
    # 向 argoexec 追加额外环境变量（一般用于调试）
    # env:
    #   - name: ARGO_TRACE
    #     value: "1"
```

---



### 四、主容器默认值

```yaml
data:
  # ── 业务容器默认配置 ──────────────────────────────────────────────────────
  # 为所有 Workflow 主容器设置全局默认值，可在模板级覆盖。
  # (v3.4+) 支持完整容器字段；v3.3 及以前仅支持 resources。
  mainContainer: |
    imagePullPolicy: IfNotPresent
    resources:
      requests:
        cpu: 100m
        memory: 64Mi
      limits:
        cpu: 500m
        memory: 512Mi
    securityContext:
      allowPrivilegeEscalation: false
      capabilities:
        drop:
          - ALL
      readOnlyRootFilesystem: true
      runAsNonRoot: true
```

---



### 五、镜像命令映射（Emissary 执行器）

```yaml
data:
  # ── 镜像入口命令映射 ──────────────────────────────────────────────────────
  # Emissary 执行器（v3.4+ 唯一支持的执行器）需要知道镜像的启动命令。
  # 镜像 Dockerfile 中有 CMD/ENTRYPOINT 时无需配置。
  # 仅在容器镜像未声明命令且 Workflow 模板也未指定 command 时才需要此项。
  images: |
    my-custom-image:v1:
      cmd: [/bin/my-entrypoint]
```

---



### 六、可观测性（Metrics / Telemetry）

```yaml
data:
  # ── Prometheus 指标 ───────────────────────────────────────────────────────
  # 默认在 :9090/metrics 暴露，启用 TLS 自签证书（v3.6+ 默认 secure:true）。
  metricsConfig: |
    enabled: true
    path: /metrics
    port: 9090
    # v3.6+ 默认开启 TLS，如需关闭可设为 false
    secure: true
    # 自定义指标缓存清除间隔（0 表示永不清除）
    metricsTTL: "10m"
    # 忽略指标采集错误，避免 Prometheus 拉取超时阻断流程
    ignoreErrors: false
    # (v3.6+) OpenTelemetry 指标时间性，Cumulative 或 Delta
    temporality: Cumulative

  # ── OpenTelemetry 遥测 ────────────────────────────────────────────────────
  # 与 metricsConfig 独立配置，可将遥测数据单独暴露在不同端口。
  # telemetryConfig: |
  #   enabled: true
  #   path: /telemetry
  #   port: 8081
  #   secure: false
```

---



### 七、事件

```yaml
data:
  # ── 节点事件 ──────────────────────────────────────────────────────────────
  # 每个 Workflow 节点完成时是否向 kube-events 写入事件。
  # 节点数量多时会大量占用 etcd 空间，大规模场景建议关闭。
  nodeEvents: |
    enabled: true

  # ── Workflow 级事件 ───────────────────────────────────────────────────────
  # (v3.6+) Workflow 状态变更时是否写入事件。
  workflowEvents: |
    enabled: true
```

---



### 八、Pod 生命周期管理

```yaml
data:
  # ── Pod GC 宽限期 ─────────────────────────────────────────────────────────
  # Workflow 完成后强制终止遗留 Pod 前的等待时间（秒）。
  # 0 表示立即强制终止；默认 30s（与 K8s 一致）。
  podGCGracePeriodSeconds: "60"

  # ── Pod GC 删除延迟 ───────────────────────────────────────────────────────
  # Pod 进入 GC 队列后延迟多久执行实际删除（默认 5s）。
  # 适当增大可避免日志/制品尚未收集完毕就被删除。
  podGCDeleteDelayDuration: 30s

  # ── 初始延迟 ──────────────────────────────────────────────────────────────
  # 适用于集群有 MutatingWebhook 的场景，防止 Webhook 修改刚创建的 Workflow。
  # initialDelay: 5s
```

---



### 九、并发同步（Semaphore / Mutex）

```yaml
data:
  # ── 跨命名空间 Semaphore 限额查询缓存 ────────────────────────────────────
  # Semaphore 限额从 ConfigMap 读取时的缓存时间（秒）。
  # 0 表示每次检查都重新读取，>0 可减少 kube-apiserver 请求。
  semaphoreLimitCacheSeconds: "0"

  # ── 多 Controller 分布式锁 ───────────────────────────────────────────────
  # (v3.7+) 当部署多个 Controller 副本或多集群时，通过数据库协调 Semaphore/Mutex。
  # 需要 PostgreSQL 或 MySQL。
  # synchronization: |
  #   controllerName: controller-1
  #   postgresql:
  #     host: pg-host
  #     port: 5432
  #     database: argo
  #     tableName: argo_sync
  #     userNameSecret:
  #       name: argo-postgres-config
  #       key: username
  #     passwordSecret:
  #       name: argo-postgres-config
  #       key: password
```

---



### 十、归档持久化

```yaml
data:
  # ── 工作流归档（Workflow Archive）────────────────────────────────────────
  # 将已完成的 Workflow 持久化到数据库，支持历史查询和重提交。
  # (v3.6+) PostgreSQL 存储列自动从 json 升级为 jsonb 提升查询性能。
  # persistence: |
  #   nodeStatusOffLoad: false      # 超大 Workflow 可开启，将节点状态写到 DB 而非 etcd
  #   archive: true                 # 开启归档
  #   archiveTTL: 180d              # 归档保留天数
  #   postgresql:
  #     host: pg-host
  #     port: 5432
  #     database: argo
  #     tableName: argo_workflows
  #     userNameSecret:
  #       name: argo-postgres-config
  #       key: username
  #     passwordSecret:
  #       name: argo-postgres-config
  #       key: password
  #     ssl: true
  #     sslMode: require
```

---



### 十一、Workflow 默认值与保留策略

```yaml
data:
  # ── 全局 Workflow 默认值 ──────────────────────────────────────────────────
  # 对所有 Workflow 注入默认的 metadata 和 spec 字段，可在 Workflow 级覆盖。
  # workflowDefaults: |
  #   spec:
  #     ttlStrategy:
  #       secondsAfterSuccess: 3600   # 成功后 1 小时自动清理
  #       secondsAfterFailure: 86400  # 失败后 1 天自动清理
  #     parallelism: 10               # 单 Workflow 内最大并行节点数

  # ── Workflow 保留数量 ─────────────────────────────────────────────────────
  # 按状态保留最近 N 个 Workflow（达到上限后自动删除最旧的）。
  # retentionPolicy: |
  #   completed: 50
  #   failed: 20
  #   errored: 20
```

---



### 十二、UI 自定义

```yaml
data:
  # ── 导航栏背景色 ──────────────────────────────────────────────────────────
  # 用于多集群环境通过颜色区分不同集群的 UI。
  # navColor: "#1a73e8"

  # ── 自定义跳转链接 ────────────────────────────────────────────────────────
  # 在 Workflow/Pod 页面添加外部系统快速链接（如日志平台、监控看板）。
  # links: |
  #   - name: 查看日志
  #     scope: pod
  #     url: http://logging-system?namespace=${metadata.namespace}&pod=${metadata.name}
  #   - name: Workflow 监控
  #     scope: workflow
  #     url: http://grafana/dashboard?workflow=${metadata.name}

  # ── 自定义列表列 ─────────────────────────────────────────────────────────
  # (v3.5+) 在 Workflow 列表页添加自定义标签/注解列，便于快速筛查。
  # columns: |
  #   - name: 业务线
  #     type: label
  #     key: argon.imgo.tv/business-unit
  #   - name: 优先级
  #     type: label
  #     key: argon.imgo.tv/priority
```

---



### 十三、制品存储

```yaml
data:
  # ── 制品仓库默认配置 ──────────────────────────────────────────────────────
  # 设置 Workflow 制品的默认存储位置，支持 S3/OSS/GCS/Azure Blob 等。
  # artifactRepository: |
  #   archiveLogs: true           # 将主容器日志作为制品归档
  #   s3:
  #     endpoint: s3.amazonaws.com
  #     bucket: my-argo-artifacts
  #     region: ap-southeast-1
  #     insecure: false
  #     accessKeySecret:
  #       name: s3-credentials
  #       key: accessKey
  #     secretKeySecret:
  #       name: s3-credentials
  #       key: secretKey
```

---



### 十四、认证与访问控制

```yaml
data:
  # ── SSO 单点登录 ──────────────────────────────────────────────────────────
  # argo-server 使用 --auth-mode=sso 时在此配置 OIDC Provider。
  # sso: |
  #   issuer: https://your-oidc-provider.com
  #   clientId:
  #     name: argo-sso-secret
  #     key: client-id
  #   clientSecret:
  #     name: argo-sso-secret
  #     key: client-secret
  #   redirectUrl: https://argo-server/oauth2/callback
  #   scopes:
  #     - groups
  #     - email
  #   rbac:
  #     enabled: false

  # ── Workflow 提交限制 ─────────────────────────────────────────────────────
  # 限制只允许通过 WorkflowTemplate 引用方式提交 Workflow（禁止直接内联提交）。
  # Strict：必须使用 workflowTemplateRef；Secure：还会校验模板未被篡改。
  # workflowRestrictions: |
  #   templateReferencing: Strict
```

---



### 十五、调试诊断

```yaml
data:
  # ── Pod Spec 日志 ─────────────────────────────────────────────────────────
  # 在 Controller 日志中打印失败/全部 Pod 的 spec，便于排查调度问题。
  # podSpecLogStrategy: |
  #   failedPod: true
  #   allPods: false

  # ── 跨集群 kubeconfig ─────────────────────────────────────────────────────
  # Controller 与工作负载不在同一集群时，指定 kubeconfig Secret。
  # kubeConfig: |
  #   secretName: kubeconfig-secret
  #   secretKey: kubeconfig
  #   mountPath: /kube/config
```

---



## 字段速查表


| 字段                           | 类型     | 是否需要重启 | 版本     | 说明                     |
| ---------------------------- | ------ | ------ | ------ | ---------------------- |
| `instanceID`                 | string | 是      | v2+    | 多 Controller 隔离        |
| `namespace`                  | string | 是      | v2+    | 限定监听命名空间               |
| `parallelism`                | string | 是      | v2+    | 全局最大并行 Workflow 数      |
| `namespaceParallelism`       | string | 是      | v2+    | 命名空间最大并行 Workflow 数    |
| `resourceRateLimit`          | YAML块  | 否      | v2+    | Pod 创建速率限制             |
| `executor`                   | YAML块  | 否      | v2.3+  | argoexec 容器配置（含 image） |
| `mainContainer`              | YAML块  | 否      | v3.4+  | 业务主容器默认值               |
| `images`                     | YAML块  | 否      | v3+    | Emissary 镜像命令映射        |
| `nodeEvents`                 | YAML块  | 否      | v2.9+  | 节点事件开关                 |
| `workflowEvents`             | YAML块  | 否      | v3.6+  | Workflow 状态事件开关        |
| `metricsConfig`              | YAML块  | 否      | v2+    | Prometheus 指标配置        |
| `telemetryConfig`            | YAML块  | 否      | v2+    | 遥测端点配置                 |
| `podGCGracePeriodSeconds`    | string | 否      | v2+    | Pod 强制终止宽限期            |
| `podGCDeleteDelayDuration`   | string | 否      | v3+    | Pod 删除延迟               |
| `semaphoreLimitCacheSeconds` | string | 否      | v3.7+  | Semaphore 限额缓存时间       |
| `synchronization`            | YAML块  | 是      | v3.7+  | 多 Controller 分布式锁      |
| `persistence`                | YAML块  | 是      | v2.5+  | 工作流归档数据库               |
| `workflowDefaults`           | YAML块  | 否      | v2.7+  | Workflow 全局默认值         |
| `retentionPolicy`            | YAML块  | 否      | v2.11+ | Workflow 保留数量          |
| `navColor`                   | string | 否      | v2+    | UI 导航栏颜色               |
| `links`                      | YAML块  | 否      | v2.7+  | UI 自定义跳转链接             |
| `columns`                    | YAML块  | 否      | v3.5+  | UI 列表自定义列              |
| `artifactRepository`         | YAML块  | 否      | v2+    | 制品默认存储                 |
| `sso`                        | YAML块  | 是      | v2.9+  | OIDC SSO 配置            |
| `workflowRestrictions`       | YAML块  | 否      | v3.1+  | Workflow 提交策略          |
| `podSpecLogStrategy`         | YAML块  | 否      | v3+    | Pod Spec 日志开关          |
| `kubeConfig`                 | YAML块  | 是      | v2.4+  | 跨集群 kubeconfig         |
| `initialDelay`               | string | 否      | v3.1+  | MutatingWebhook 初始延迟   |


---



## 注意事项

1. `data` **下所有多行值字段均须使用** `|` **格式**，写成普通字符串会导致解析失败
2. `executor.image` **与** `--executor-image` **CLI 参数二选一**，ConfigMap 方式是 v3.4+ 推荐，CLI 参数优先级更高
3. `namespaceParallelism` **与** `parallelism` **独立生效**，两者可同时配置互为补充
4. **修改 ConfigMap 后 Controller 不会自动感知所有字段变更**，涉及 `parallelism`、`namespace`、`instanceID`、`persistence`、`synchronization`、`sso`、`kubeConfig` 等需重启 Controller：
  ```bash
   kubectl -n argo rollout restart deployment/workflow-controller
  ```

