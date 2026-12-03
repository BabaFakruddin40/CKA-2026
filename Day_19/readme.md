# Day 19: NetworkPolicies

A NetworkPolicy is a namespaced API object that specifies allowed ingress and/or egress traffic for selected Pods. It can help implement least-privilege network access between workloads.

## Important behavior

- NetworkPolicy selects Pods using `podSelector` and can define ingress rules, egress rules, or both.
- Policies are additive: traffic allowed by any applicable policy is permitted.
- A policy only changes traffic behavior when the cluster's network plugin implements NetworkPolicy.
- A Pod is isolated for a traffic direction when a policy selects it for that direction; allowed traffic must then match at least one applicable rule.
- Be deliberate with DNS and other required egress when applying default-deny policies.

## Example: allow ingress from frontend Pods

This policy selects backend Pods in the policy's namespace and allows ingress from Pods labeled `app: frontend` in that same namespace. It allows all ports from those selected source Pods; add `ports` if you need to restrict the destination ports.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend-to-backend
  namespace: default
spec:
  podSelector:
    matchLabels:
      app: backend
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: frontend
```

To select Pods from a different namespace, use a `namespaceSelector` as well as a `podSelector` in the same peer entry when both conditions must match.

## Apply and inspect

```bash
kubectl apply -f netpol.yaml
kubectl get networkpolicies
kubectl describe networkpolicy allow-frontend-to-backend
kubectl get pods --show-labels
```

Network policy enforcement must be verified with connectivity tests in the target cluster; merely seeing the resource does not prove that the CNI enforces it.

## Related manifests

- `netpol.yaml` — NetworkPolicy example.
- `three-tier.yaml` and `manifest.yaml` — related workload manifests.

## Further reading

See the [Kubernetes NetworkPolicies documentation](https://kubernetes.io/docs/concepts/services-networking/network-policies/).
