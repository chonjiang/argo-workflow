# TC-01：中度 — DAG 并行与参数传递

## 测试目标

| 项 | 说明 |
|---|---|
| 复杂度 | ★★★☆☆（中度） |
| 预计耗时 | 3～5 分钟 |
| 覆盖场景 | DAG 依赖、并行分支、步骤间参数传递、多容器模板 |
| 任务类型 | `container` |

验证工作流编排基础能力：多步骤 DAG、并行执行、上游输出作为下游输入。

## 前置条件

- 镜像 `hub.imgo.tv/argon/alpine:3.19` 已同步至内网仓库
- 命名空间 `argon` 已创建，并配置 `argon-argo-workflow` ServiceAccount 及 RBAC（见部署手册）
- 命名空间 `argon` 已配置 `imagePullSecrets`（如需）

## 执行方式

```bash
kubectl apply -f - <<'EOF'
# 将下方 Workflow YAML 粘贴于此
EOF

# 或保存为 tc01.yaml 后：
argo submit -n argon --watch tc01.yaml
```

## 预期结果

- Workflow 最终状态：`Succeeded`
- `preprocess`、`feature-extract` 并行完成后，`merge` 再执行
- `finalize` 日志中包含 `merged-result=preprocess:ok|feature:ok`

## 完整 YAML

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Workflow
metadata:
  generateName: tc01-dag-parallel-
  namespace: argon
  labels:
    test-suite: argo-upgrade
    test-case: tc01
    complexity: medium
spec:
  entrypoint: main-dag
  serviceAccountName: argon-argo-workflow
  arguments:
    parameters:
      - name: input-id
        value: "video-20260703-001"

  templates:
    - name: main-dag
      dag:
        tasks:
          - name: preprocess
            template: preprocess
            arguments:
              parameters:
                - name: input-id
                  value: "{{workflow.parameters.input-id}}"

          - name: feature-extract
            template: feature-extract
            arguments:
              parameters:
                - name: input-id
                  value: "{{workflow.parameters.input-id}}"

          - name: merge
            dependencies: [preprocess, feature-extract]
            template: merge
            arguments:
              parameters:
                - name: preprocess-result
                  value: "{{tasks.preprocess.outputs.parameters.result}}"
                - name: feature-result
                  value: "{{tasks.feature-extract.outputs.parameters.result}}"

          - name: finalize
            dependencies: [merge]
            template: finalize
            arguments:
              parameters:
                - name: merged-result
                  value: "{{tasks.merge.outputs.parameters.merged}}"

    - name: preprocess
      inputs:
        parameters:
          - name: input-id
      outputs:
        parameters:
          - name: result
            valueFrom:
              path: /tmp/result.txt
      container:
        image: hub.imgo.tv/argon/alpine:3.19
        command: [sh, -c]
        args:
          - |
            echo "preprocessing {{inputs.parameters.input-id}}"
            sleep 30
            echo "ok" > /tmp/result.txt
            cat /tmp/result.txt

    - name: feature-extract
      inputs:
        parameters:
          - name: input-id
      outputs:
        parameters:
          - name: result
            valueFrom:
              path: /tmp/result.txt
      container:
        image: hub.imgo.tv/argon/alpine:3.19
        command: [sh, -c]
        args:
          - |
            echo "extracting features for {{inputs.parameters.input-id}}"
            sleep 45
            echo "ok" > /tmp/result.txt

    - name: merge
      inputs:
        parameters:
          - name: preprocess-result
          - name: feature-result
      outputs:
        parameters:
          - name: merged
            valueFrom:
              path: /tmp/merged.txt
      container:
        image: hub.imgo.tv/argon/alpine:3.19
        command: [sh, -c]
        args:
          - |
            echo "preprocess:{{inputs.parameters.preprocess-result}}|feature:{{inputs.parameters.feature-result}}" > /tmp/merged.txt
            sleep 20
            cat /tmp/merged.txt

    - name: finalize
      inputs:
        parameters:
          - name: merged-result
      container:
        image: hub.imgo.tv/argon/alpine:3.19
        command: [sh, -c]
        args:
          - |
            echo "merged-result={{inputs.parameters.merged-result}}"
            sleep 10
            echo "workflow completed"
```
