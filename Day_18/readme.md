# Day 18: Role-Based Access Control (RBAC)

RBAC is Kubernetes authorization based on permissions granted to identities. It is enforced by the API server and is commonly used to follow the principle of least privilege.

## RBAC resources

| Resource | Scope | Purpose |
|---|---|---|
| `Role` | Namespace | Defines permissions on resources within one namespace. |
| `RoleBinding` | Namespace | Grants a Role or ClusterRole's permissions to subjects in a namespace. |
| `ClusterRole` | Cluster | Defines reusable permissions, including cluster-scoped resources or namespaced-resource rules. |
| `ClusterRoleBinding` | Cluster | Grants a ClusterRole to subjects across the cluster. |
| `ServiceAccount` | Namespace | Provides an identity for workloads and other automation. |

A RoleBinding can reference a ClusterRole while granting its namespaced permissions only in the RoleBinding's namespace. A ClusterRoleBinding grants the referenced ClusterRole at cluster scope.

## Example: read-only Pod access in one namespace

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: default
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: pod-reader-binding
  namespace: default
subjects:
  - kind: ServiceAccount
    name: app-reader
    namespace: default
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: pod-reader
```

Create the `app-reader` ServiceAccount before applying this example. Avoid wildcard resources or verbs unless there is a clear, reviewed need.

## Useful commands

```bash
kubectl get roles,rolebindings -n default
kubectl get clusterroles,clusterrolebindings
kubectl auth can-i list pods --as=system:serviceaccount:default:app-reader -n default
kubectl describe role pod-reader -n default
```

Use impersonation checks only when your identity is authorized to impersonate the requested subject.

## Best practices

- Grant only the actions and resources a subject needs.
- Prefer namespace-scoped Roles and RoleBindings when possible.
- Review bindings regularly and test policies in a safe environment.
- Protect ServiceAccount credentials and avoid unnecessary API access from Pods.

## References

- [RBAC authorization](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)
- [Configure ServiceAccounts for Pods](https://kubernetes.io/docs/tasks/configure-pod-container/configure-service-account/)
- Review the CSR and certificate references in the original lesson notes where relevant.
