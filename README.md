# CKA-2026: Kubernetes Learning Notes

A practical, day-by-day learning repository for Kubernetes and Certified Kubernetes Administrator (CKA) preparation. It contains concise explanations, command references, YAML manifests, diagrams, and hands-on examples.

> These notes are for learning and practice. Verify commands and API behavior against the Kubernetes version and cluster environment you use.

## Learning path

| Day | Topic | Notes and materials |
|---|---|---|
| 1 | Containers and Docker fundamentals | [Day 1](Day_1/README.md) |
| 2 | Kubernetes architecture | [Day 2](Day_2/README.md) · [architecture PDF](Day_2/k8s%20Architecture.pdf) |
| 3 | Pods and kubectl basics | [Day 3](Day_3/README.md) |
| 4 | Deployments and workload controllers | [Day 4](Day_4/README.md) |
| 5 | Services and service discovery | [Day 5](Day_5/README.md) · [services PDF](Day_5/K8s%20services.pdf) |
| 6 | Namespaces | [Day 6](Day_6/README.md) |
| 7 | Multi-container Pods, Jobs, CronJobs, and DaemonSets | [Day 7](Day_7/README.md) |
| 8 | Scheduling, static Pods, labels, and selectors | [Day 8](Day_8/README.md) |
| 9 | Taints, tolerations, and node selection | [Day 9](Day_9/README.md) |
| 10 | Node and Pod affinity | [Day 10](Day_10/README.md) |
| 11 | CPU and memory requests and limits | [Day 11](Day_11/README.md) |
| 12 | Horizontal and vertical autoscaling | [Day 12](Day_12/README.md) · [autoscaling PDF](Day_12/K8s%20Autoscaling%20concepts.pdf) |
| 13 | Container health probes | [Day 13](Day_13/README.md) |
| 14 | ConfigMaps and Secrets | [Day 14](Day_14/README.md) |
| 15 | TLS, certificates, and trust chains | [Day 15](Day_15/README.md) |
| 16 | Kubernetes certificate requests | [Day 16](Day_16/README.md) · [CSR manifest](Day_16/csr.yaml) |
| 17 | Authentication, authorization, and kubeconfig | [Day 17](Day_17/README.md) |
| 18 | Role-based access control (RBAC) | [Day 18](Day_18/readme.md) |
| 19 | NetworkPolicies | [Day 19](Day_19/readme.md) |

## Repository contents

- `Day_1/`–`Day_19/`: lesson notes and related examples or manifests.
- `hands_on_lab/`, `hands_on_lab_1/`: application deployment practice.
- `helm/`: Helm notes and a sample chart.
- `Kustomize/`: Kustomize notes.
- `day_21_*`–`day_30_*`: additional notes on storage, DNS, networking, upgrades, etcd backup, monitoring, troubleshooting, and exam tips.
- `Interview_Questions/`: interview preparation material.

## Suggested setup

You will need a Kubernetes cluster and `kubectl`. The examples can be practiced with a local cluster such as kind or Minikube, or in a suitable lab environment. Some exercises also use Docker, Helm, or cluster add-ons such as Metrics Server and a CNI plugin; check the lesson notes before running them.

Check cluster access and version:

```bash
kubectl cluster-info
kubectl get nodes -o wide
kubectl version --client
```

Apply and inspect a manifest:

```bash
kubectl apply -f path/to/manifest.yaml
kubectl get all
kubectl describe <resource> <name>
kubectl delete -f path/to/manifest.yaml
```

## How to use these notes

1. Read the lesson overview and review the manifests in that day's directory.
2. Apply examples only in a test cluster or namespace where you have permission.
3. Inspect the resulting resources with `kubectl get`, `describe`, and logs/events.
4. Clean up lab resources when finished.
5. Practice the task from memory and confirm the result with Kubernetes documentation.

## References

- [Kubernetes documentation](https://kubernetes.io/docs/)
- [kubectl reference](https://kubernetes.io/docs/reference/kubectl/)
- [CKA certification](https://www.cncf.io/training/certification/cka/)
