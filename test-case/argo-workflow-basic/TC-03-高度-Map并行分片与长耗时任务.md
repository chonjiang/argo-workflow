# TC-03：高度 — Map 并行分片与长耗时任务

## 测试目标

| 项 | 说明 |
|---|---|
| 复杂度 | ★★★★☆（高度） |
| 预计耗时 | **12～15 分钟**（并行执行，墙钟时间约等于单分片耗时） |
| 覆盖场景 | `withParam` Map 分片、Fan-out/Fan-in、长耗时 Pod、并行 Pod 删除与资源回收 |
| 任务类型 | `container`（Map + Reduce 模式，模拟 Argon 视频分片处理） |

验证大规模并行提交时 Controller 调度能力，以及长耗时任务完成后的 Pod 回收效率（对应升级规划中的性能痛点）。

## 前置条件

- 镜像 `hub.imgo.tv/argon/alpine:3.19` 已同步
- 集群有足够资源同时运行 8 个 Pod（`parallelism` 限制为 8）
- RBAC 与 `imagePullSecrets` 已配置

## 执行方式

```bash
argo submit -n argon --watch tc03.yaml
```

## 预期结果

- `map-shard` 启动 12 个并行分片 Pod（受 `parallelism: 8` 限制，分批执行）
- 全部分片完成后 `reduce` 汇总执行
- Workflow 最终状态：`Succeeded`
- 总耗时约 12～15 分钟

## 可观测性验证点

1. 高峰期同时 Running 的 Pod 数不超过 8
2. 任务结束后 Pod 应在合理时间内被删除（观察 `kubectl get pods -n argon -w`）
3. UI 中可查看 12 个分片节点的并行/串行执行时序

## 完整 YAML

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Workflow
metadata:
  generateName: tc03-map-parallel-long-
  namespace: argon
  labels:
    test-suite: argo-upgrade
    test-case: tc03
    complexity: high
    duration: long
spec:
  entrypoint: map-reduce
  serviceAccountName: argon-argo-workflow
  parallelism: 8

  templates:
    - name: map-reduce
      dag:
        tasks:
          - name: generate-shards
            template: gen-shards
          - name: map
            dependencies: [generate-shards]
            template: map-shard
            arguments:
              parameters:
                - name: shard-id
                  value: "{{item}}"
            withParam: "{{tasks.generate-shards.outputs.parameters.shard-list}}"
          - name: reduce
            dependencies: [map]
            template: reduce
            arguments:
              parameters:
                - name: shard-count
                  value: "{{tasks.generate-shards.outputs.parameters.count}}"

    - name: gen-shards
      outputs:
        parameters:
          - name: count
            value: "12"
          - name: shard-list
            valueFrom:
              path: /tmp/shards.json
      container:
        image: hub.imgo.tv/argon/alpine:3.19
        command: [sh, -c]
        args:
          - |
            # 生成 12 个分片 ID
            echo '["shard-01","shard-02","shard-03","shard-04","shard-05","shard-06","shard-07","shard-08","shard-09","shard-10","shard-11","shard-12"]' > /tmp/shards.json
            cat /tmp/shards.json

    - name: map-shard
      inputs:
        parameters:
          - name: shard-id
      metadata:
        labels:
          test.observability/scenario: map-shard
          test.observability/shard: "{{inputs.parameters.shard-id}}"
      container:
        image: hub.imgo.tv/argon/alpine:3.19
        resources:
          requests:
            cpu: 100m
            memory: 128Mi
          limits:
            cpu: 500m
            memory: 256Mi
        command: [sh, -c]
        args:
          - |
            SHARD="{{inputs.parameters.shard-id}}"
            echo "processing shard=$SHARD start=$(date -Iseconds)"
            # 模拟视频分片转码：每片约 10 分钟
            for i in $(seq 1 10); do
              echo "shard=$SHARD progress=$((i*10))%"
              sleep 60
            done
            echo "shard=$SHARD done end=$(date -Iseconds)"

    - name: reduce
      inputs:
        parameters:
          - name: shard-count
      container:
        image: hub.imgo.tv/argon/alpine:3.19
        command: [sh, -c]
        args:
          - |
            echo "reducing {{inputs.parameters.shard-count}} shards"
            sleep 30
            echo "reduce completed"
```
