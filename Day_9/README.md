# Day 9: Taints, Tolerations, and Node Selection

Taints and tolerations influence scheduling. A taint is applied to a node; a toleration on a Pod allows it to be considered for that node. A toleration does not guarantee placement there—other scheduling constraints still apply.

## Taint effects

| Effect | Behavior |
|---|---|
| `NoSchedule` | New Pods that do not tolerate the taint are not scheduled on the node. |
| `PreferNoSchedule` | The scheduler tries to avoid placing non-tolerating Pods on the node, but this is a preference, not a guarantee. |
| `NoExecute` | Non-tolerating Pods are evicted, and new non-tolerating Pods are not scheduled. A toleration can specify `tolerationSeconds`. |

## Common commands

```bash
kubectl taint nodes NODE_NAME dedicated=workload:NoSchedule
kubectl describe node NODE_NAME
kubectl taint nodes NODE_NAME dedicated-
```

The final command removes that taint key. Confirm the node and taint before changing a shared cluster.

## Example toleration

```yaml
spec:
  tolerations:
    - key: dedicated
      operator: Equal
      value: workload
      effect: NoSchedule
```

## Node labels and nodeSelector

A `nodeSelector` schedules a Pod only onto nodes with all specified labels. It does not create labels or override taints.

```bash
kubectl label nodes NODE_NAME workload= batch
kubectl get nodes --show-labels
```

Example Pod fragment:

```yaml
spec:
  nodeSelector:
    workload: batch
```

## Practice

Use the supplied toleration manifests in a lab cluster. Add a taint, observe scheduling behavior for Pods with and without a matching toleration, then remove the taint during cleanup.
