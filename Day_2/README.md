# Day 2: Kubernetes Architecture

Kubernetes is a declarative platform for orchestrating containerized workloads. The control plane exposes the Kubernetes API and reconciles the desired cluster state; worker nodes run application Pods.

## Control plane components

| Component | Responsibility |
|---|---|
| `kube-apiserver` | Provides the Kubernetes API and validates and processes API requests. |
| `etcd` | Stores Kubernetes cluster state. Protect and back up this data carefully. |
| `kube-scheduler` | Selects a suitable node for each unscheduled Pod. |
| `kube-controller-manager` | Runs controllers that reconcile observed state toward declared desired state. |
| `cloud-controller-manager` | Optional integration with a cloud provider for services such as node and load-balancer management. |

## Node components

| Component | Responsibility |
|---|---|
| `kubelet` | Ensures the Pods assigned to a node are running according to their specifications. |
| Container runtime | Pulls images and runs containers through the Container Runtime Interface (CRI), for example containerd or CRI-O. |
| `kube-proxy` | When used by the cluster, programs node networking rules for Service traffic. Some networking implementations replace or omit it. |

Pods are Kubernetes' smallest deployable units. A Pod can contain one or more co-located containers that share networking and may share volumes.

## Request flow example

When you apply a Deployment manifest:

1. `kubectl` sends the request to the API server.
2. The API server validates the request and persists the desired state in `etcd`.
3. Controllers create or update the required ReplicaSet and Pods.
4. The scheduler assigns eligible Pods to nodes.
5. Each node's kubelet asks the container runtime to make the assigned Pods run.
6. Networking components provide Pod and Service connectivity.

## Common add-ons

- **CoreDNS** provides DNS-based service discovery.
- **CNI plugin** provides Pod networking; behavior depends on the selected implementation.
- **Metrics Server** provides resource metrics commonly used by `kubectl top` and the HPA.
- **Ingress controller** implements HTTP(S) routing for Ingress resources.

## Useful commands

```bash
kubectl cluster-info
kubectl get nodes -o wide
kubectl get pods -A
kubectl get componentstatuses   # Deprecated in current Kubernetes; may not be available
```

## Further reading

See the [Kubernetes architecture documentation](https://kubernetes.io/docs/concepts/architecture/) and the included [architecture PDF](k8s%20Architecture.pdf).
