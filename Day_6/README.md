# Day 6: Namespaces

Namespaces organize namespaced Kubernetes resources within a cluster. They help separate teams, applications, or environments and can be used with RBAC, quotas, and policies. Namespaces are not a security boundary by themselves.

## Common namespaces

- `default` — used when no namespace is specified.
- `kube-system` — contains many cluster-managed resources.
- `kube-public` — readable by all users by default; use depends on the cluster.
- `kube-node-lease` — contains node lease objects used for heartbeats.

## Common commands

```bash
kubectl get namespaces
kubectl create namespace development
kubectl get pods -n development
kubectl config set-context --current --namespace=development
kubectl config view --minify
kubectl delete namespace development
```

Deleting a namespace also deletes its namespaced resources, so verify the target before running the delete command.

## Service DNS across namespaces

A Service can be addressed by its short name from the same namespace. From another namespace, use a qualified name such as:

```text
service-name.namespace.svc.cluster.local
```

For example, a Service named `api` in `production` is commonly reachable as `api.production` from another namespace, subject to DNS and network policy configuration.

## Practice

Create a namespace, deploy a workload into it, list the resources with `-n`, and compare the results with `kubectl get pods -A`. Review the namespace manifest in `ns.yaml`.
