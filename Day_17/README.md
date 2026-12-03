# Day 17: Authentication, Authorization, and kubeconfig

Kubernetes separates **authentication** (who is making the request) from **authorization** (whether that identity may perform the requested action). The API server is the entry point for Kubernetes API requests.

## kubeconfig

A kubeconfig file stores references to clusters, users, contexts, and default namespaces. `kubectl` commonly reads `$HOME/.kube/config`, though the file can be selected with `KUBECONFIG` or `--kubeconfig`. Kubeconfig files can contain credentials or references to credential plugins; protect them accordingly.

```bash
kubectl config get-contexts
kubectl config current-context
kubectl config use-context CONTEXT_NAME
kubectl config view --minify
```

## API server and control-plane manifests

In kubeadm-style installations, control-plane components may be run as static Pods configured in `/etc/kubernetes/manifests` on the control-plane node. The exact access method varies by environment. In a local kind cluster, nodes are containers, so `docker exec` is sometimes used for lab inspection; do not assume that applies to managed clusters.

## Authorization

The API server can use authorization modes such as RBAC and Node authorization. RBAC grants permissions through Roles or ClusterRoles bound to users, groups, or ServiceAccounts. Grant the minimum permissions required.

Check what your current identity can do:

```bash
kubectl auth can-i get pods
kubectl auth can-i create deployments -n default
```

## References

- [Organizing cluster access with kubeconfig](https://kubernetes.io/docs/concepts/configuration/organize-cluster-access-kubeconfig/)
- [Configure access to multiple clusters](https://kubernetes.io/docs/tasks/access-application-cluster/configure-access-multiple-clusters/)
- `kube-apiserver` component documentation: [Kubernetes components](https://kubernetes.io/docs/concepts/overview/components/)
