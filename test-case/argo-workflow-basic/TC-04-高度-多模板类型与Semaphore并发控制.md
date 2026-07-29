# TC-04：高度 — 多模板类型与 Semaphore 并发控制

## 测试目标

| 项 | 说明 |
|---|---|
| 复杂度 | ★★★★☆（高度） |
| 预计耗时 | 8～10 分钟 |
| 覆盖场景 | `container` + `script` 混合模板、Semaphore 并发限流、CronWorkflow 触发 |
| 任务类型 | `container`、`script`、`CronWorkflow` |

验证 v3.6+ 多 Semaphore 并发治理能力，以及不同类型任务模板的混合编排。

## 前置条件

1. 镜像 `hub.imgo.tv/argon/alpine:3.19` 已同步
2. **先创建 Semaphore ConfigMap**（仅需一次）：

```bash
kubectl apply -n argon -f - <<'EOF'
apiVersion: v1
kind: ConfigMap
metadata:
  name: tc04-semaphore
  namespace: argon
data:
  limit: "2"
EOF
```

3. RBAC 与 `imagePullSecrets` 已配置

## 执行方式

### 方式 A：直接提交 Workflow

```bash
argo submit -n argon --watch tc04-workflow.yaml
```

### 方式 B：通过 CronWorkflow 定时触发（可选）

```bash
kubectl apply -n argon -f tc04-cron.yaml
# 手动触发一次（无需等待 cron 调度）
argo cron create tc04-cron.yaml -n argon
```

## 预期结果

- 6 个 `limited-worker` 任务受 Semaphore 限制，**同时最多 2 个**处于 Running
- `script-analyze` 在 container 任务完成后执行
- Workflow 最终状态：`Succeeded`

## 可观测性验证点

1. 观察 `limited-worker` Pod 启动时间差，验证 Semaphore 限流生效
2. `script-analyze` 的 init/wait 容器日志可正常查看
3. Metrics `pod_pending_count` 在限流期间应有升高

## 完整 YAML — Workflow

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Workflow
metadata:
  generateName: tc04-semaphore-mixed-
  namespace: argon
  labels:
    test-suite: argo-upgrade
    test-case: tc04
    complexity: high
spec:
  entrypoint: main
  serviceAccountName: argon-argo-workflow

  templates:
    - name: main
      dag:
        tasks:
          - name: workers
            template: limited-worker
            arguments:
              parameters:
                - name: worker-id
                  value: "{{item}}"
            withParam: '["w1","w2","w3","w4","w5","w6"]'
          - name: analyze
            dependencies: [workers]
            template: script-analyze

    - name: limited-worker
      inputs:
        parameters:
          - name: worker-id
      synchronization:
        semaphores:
          - configMapKeyRef:
              name: tc04-semaphore
              key: limit
      metadata:
        labels:
          test.observability/scenario: semaphore-limited
          test.observability/worker: "{{inputs.parameters.worker-id}}"
      container:
        image: hub.imgo.tv/argon/alpine:3.19
        command: [sh, -c]
        args:
          - |
            echo "worker={{inputs.parameters.worker-id}} start=$(date -Iseconds)"
            sleep 90
            echo "worker={{inputs.parameters.worker-id}} done"

    - name: script-analyze
      script:
        image: hub.imgo.tv/argon/alpine:3.19
        command: [sh]
        source: |
          echo "=== script template analysis ==="
          echo "hostname=$(hostname)"
          echo "time=$(date -Iseconds)"
          # 模拟结果分析脚本
          for i in 1 2 3 4 5; do
            echo "analyzing batch $i/5"
            sleep 20
          done
          echo "analysis completed"
```

## 完整 YAML — CronWorkflow（可选）

```yaml
apiVersion: argoproj.io/v1alpha1
kind: CronWorkflow
metadata:
  name: tc04-cron-semaphore
  namespace: argon
  labels:
    test-suite: argo-upgrade
    test-case: tc04-cron
spec:
  schedules:
    - "0 2 * * *"
  timezone: "Asia/Shanghai"
  concurrencyPolicy: Forbid
  startingDeadlineSeconds: 300
  workflowSpec:
    entrypoint: main
    serviceAccountName: argon-argo-workflow
    templates:
      - name: main
        dag:
          tasks:
            - name: cron-check
              template: cron-check

      - name: cron-check
        container:
          image: hub.imgo.tv/argon/alpine:3.19
          command: [sh, -c]
          args:
            - |
              echo "cron triggered at $(date -Iseconds)"
              sleep 30
```

> CronWorkflow 默认每天凌晨 2 点触发；测试时建议用 `argo cron create` 后手动 `argo cron submit tc04-cron-semaphore -n argon` 立即触发。
