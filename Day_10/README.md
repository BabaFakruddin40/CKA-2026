# Day 10: Node and Pod Affinity

Affinity and anti-affinity express scheduling preferences or requirements based on labels. They provide more expressive placement rules than `nodeSelector` alone.

## Node affinity

Node affinity matches labels on Nodes:

- `requiredDuringSchedulingIgnoredDuringExecution` is a hard requirement at scheduling time. A Pod remains scheduled if labels later change; the `IgnoredDuringExecution` wording is important.
- `preferredDuringSchedulingIgnoredDuringExecution` is a preference. The scheduler can place the Pod elsewhere if no preferred node is available.

## Inter-Pod affinity and anti-affinity

These rules match labels on other Pods, optionally within a topology such as a node or zone. Affinity can encourage co-location; anti-affinity can discourage or prevent it. Strong rules can make Pods unschedulable if the cluster cannot satisfy them.

## Example: required node affinity

```yaml
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
          - matchExpressions:
              - key: kubernetes.io/os
                operator: In
                values:
                  - linux
```

## Inspect scheduling results

```bash
kubectl get nodes --show-labels
kubectl describe pod POD_NAME
kubectl get events --sort-by=.metadata.creationTimestamp
```

If a Pod remains `Pending`, inspect scheduler events for unsatisfied affinity, missing labels, taints, or insufficient resources.

## Practice

Review `pod_affinity.yaml`, identify the label and topology requirements, and compare the intended rules with the labels available in your lab cluster.
