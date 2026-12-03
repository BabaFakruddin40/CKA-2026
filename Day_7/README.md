# Day 7: Multi-container Pods and Workload Types

This lesson introduces containers that work together inside a Pod and controllers for finite or node-level workloads.

## Multi-container patterns

Containers in the same Pod share the Pod network namespace and can communicate over `localhost`. They can also share mounted volumes. Use this pattern when containers are tightly coupled and must be scheduled together.

- **Init container:** runs to completion before application containers start. Init containers run sequentially. Their configuration is part of the Pod template; changing an immutable running Pod generally requires replacing it through its controller.
- **Sidecar:** a supporting container that runs alongside the main application container, for example to provide a tightly coupled helper function.

## Jobs, CronJobs, and DaemonSets

| Resource | Purpose | Typical example |
|---|---|---|
| Job | Runs work to completion, with retries as configured. | Batch processing or a one-time migration. |
| CronJob | Creates Jobs on a schedule. | Periodic cleanup or report generation. |
| DaemonSet | Ensures a Pod runs on each eligible node (or selected subset). | Node monitoring or log collection agent. |

A ReplicaSet with `replicas: 3` means three Pods total, not three Pods per node. A DaemonSet is used when placement on each eligible node is the goal. The exact eligible nodes can be affected by selectors, affinity, taints, and tolerations.

## Useful commands

```bash
kubectl get jobs,cronjobs,daemonsets
kubectl describe job JOB_NAME
kubectl get pods -o wide
kubectl logs POD_NAME
```

## Practice

Inspect the DaemonSet and Pod examples in this directory. Identify which workloads should run to completion, on a schedule, or on every eligible node, and choose the matching controller.
