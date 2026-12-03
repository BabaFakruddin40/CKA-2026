# Day 11: CPU and Memory Requests and Limits

Containers can declare resource **requests** and **limits**. Requests influence scheduling; limits constrain resource use at runtime. CPU and memory are the most common resources to configure.

## Requests versus limits

- **Request:** the amount Kubernetes uses when deciding whether a node has enough capacity to schedule a Pod. It is not a reservation of dedicated CPU time in every environment.
- **CPU limit:** a maximum CPU usage level. On Linux, enforcement commonly uses throttling.
- **Memory limit:** a maximum memory boundary. A container that exceeds it may be terminated by the kernel with an out-of-memory (OOM) event.

If a limit is specified without a request, Kubernetes may default the request to the limit, subject to admission configuration. Namespace quotas and LimitRanges can also affect effective values.

## Example

```yaml
resources:
  requests:
    cpu: "100m"
    memory: "128Mi"
  limits:
    cpu: "500m"
    memory: "256Mi"
```

`100m` CPU is one tenth of a CPU core. Tune values based on workload measurements rather than copying example values blindly.

## Inspect resource configuration and usage

```bash
kubectl describe pod POD_NAME
kubectl top pod POD_NAME       # Requires Metrics Server
kubectl top nodes              # Requires Metrics Server
```

## Practice

Review the resources configured in the manifests for this lesson. Observe scheduling and runtime behavior after applying requests and limits in a test namespace.
