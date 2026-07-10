
## 完整链路与工作流

1. **Workflow（由Argon平台组装提交）**：pod模板或 `podMetadata` 带上 `elect`、`use-constraints` 注解声明。
2. **任务 Pod**：Argo 将 Workflow 级 nodeSelector 分发到各子任务 Pod（与模板级等按 Argo 继承/叠加规则生效）
3. **源集群准入（proxy pod）**：识别 `elect`，在代理 Pod 上写入 `virtual-kubelet.io/provider`、`admiralty-proxy` 调度器，并在 `use-constraints` 生效时把原始 `nodeSelector` 等合并进代理 Pod。
4. **源集群虚拟节点与目标集群节点标签自动对齐**：目标集群的`downstream下游控制器`将真实 Node 标签同步到 `ClusterSummary.Labels` (单例 singleton)的`Labels`; 源集群的`upstream上游控制器`读对应目标集群的 `ClusterSummary`的 `Labels`，并合并同步到源集群的虚拟 Node 上；标签键值对须与子任务 Pod 的 `nodeSelector` 键值一致，代理 Pod 才能匹配到对应 Target。
5. **源集群调度（admiralty-proxy）**：代理 Pod **绑定**到唯一匹配的虚拟 Node（`spec.nodeName`），即选定目标集群。
6. **目标集群**：在该 Target 上创建 delegate/candidate，实际工作负载在目标集群运行。

---

## 流程图

<img src="./image-directed-scheduling.png" width="65%">


## 标签/注解（按顺序）说明

<table>
<thead>
<tr><th>步骤</th><th>资源对象</th><th>标签/注解</th></tr>
</thead>
<tbody>
<tr>
<td>1</td>
<td><code>Workflow</code>（argon 平台组装生成）</td>
<td><pre><code># Argo 将 Workflow 级 nodeSelector 分发到各子任务 Pod（与模板级等按 Argo 继承/叠加规则生效）
spec:
  nodeSelector:
    # 约定调度标签，用于匹配虚拟节点
    argon-virtual-cluster/admiralty: admiralty-tencent-tke-material
</code></pre></td>
</tr>
<tr>
<td>2</td>
<td><code>Workflow</code>（argon 平台组装生成）</td>
<td><pre><code># 通常由 Workflow级别 spec.podMetadata（线上做法，派生出的任务 Pod 都会继承） 或 pod模板级别 metadata写入：
spec:
  templates:
    - container
      metadata:
        annotations:
          # 表示要参与多集群调度
          multicluster.admiralty.io/elect: ""
          # 原始 Pod 的 NodeSelector/Tolerations/Affinity 等用于代理 Pod 在源集群选虚拟节点
          multicluster.admiralty.io/use-constraints-from-spec-for-proxy-pod-scheduling: ""
</code></pre></td>
</tr>
<tr>
<td>3</td>
<td><code>代理 Pod</code>（准入后）</td>
<td><pre><code>metadata:
  annotations:
    # 模版继承，表示要参与多集群调度
    multicluster.admiralty.io/elect: ''
    multicluster.admiralty.io/use-constraints-from-spec-for-proxy-pod-scheduling: ''
  labels:
    # 用于跨集群回收
    multicluster.admiralty.io/has-finalizer: "true"
spec:
  # 调度器名称
  schedulerName: admiralty-proxy-2
  nodeSelector:
    argon-virtual-cluster/admiralty: admiralty-tencent-tke-material
    # # 虚拟节点提供者
    virtual-kubelet.io/provider: admiralty
  tolerations:
    - key: virtual-kubelet.io/provider
      value: admiralty
</code></pre></td>
</tr>
<tr>
<td>4</td>
<td><code>源集群虚拟 Node</code>/<code>目标集群 ClusterSummary</code>/<code>目标集群真实 Node</code></td>
<td><pre><code># 虚拟Node标签自动同步过程：源集群虚拟 Node Lable <--> 目标集群 ClusterSummary Lable <--> 目标集群真实 Node Lable
metadata:
  labels:
    argon-virtual-cluster/admiralty: admiralty-tencent-tke-material
    # Admiralty内部用来标识虚拟节点的保留标签，会默认打在虚拟节点上，不应出现在目标集群的真实工作节点上
    virtual-kubelet.io/provider: admiralty
</code></pre></td>
</tr>
<tr>
<td>5</td>
<td><code>Proxy Pod</code>、<code>Delegate Pod</code>（调度绑定后添加调度结果）</td>
<td><pre><code># 源集群 admiralty-proxy 调度器先绑定虚拟 Node；目标侧再创建 delegate/candidate
spec:
  nodeName: admiralty-tencent-tke-material-778741d6ff
</code></pre></td>
</tr>
</tbody>
</table>

**前提**：Namespace 带 `multicluster-scheduler=enabled`；`elect` 的值为空字符串即可，语义为「存在即启用」。



