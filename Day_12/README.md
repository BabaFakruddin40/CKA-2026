# Day 12: Kubernetes Autoscaling

Kubernetes supports different scaling approaches. Autoscaling requires suitable workload configuration and, for resource-based metrics, an available metrics source.

## Scaling approaches

- **Horizontal scaling:** adjusts the number of workload replicas. The HorizontalPodAutoscaler (HPA) can adjust a target such as a Deployment based on observed metrics.
- **Vertical scaling:** adjusts resource requests and limits for workload containers. The VerticalPodAutoscaler (VPA) is a separate project and must be installed; its update behavior depends on configuration and workload support.
- **Cluster scaling:** changes the number or size of cluster nodes and usually depends on infrastructure-specific tooling.

Resource-based HPA decisions commonly rely on Metrics Server. For CPU utilization targets expressed as a percentage of requests, configure appropriate CPU requests on the target containers.

## Create and inspect an HPA

```bash
kubectl autoscale deployment php-apache --cpu-percent=50 --min=1 --max=10
kubectl get hpa
kubectl describe hpa php-apache
kubectl get hpa php-apache --watch
```

The command assumes a Deployment named `php-apache` already exists and Metrics Server is available. The HPA adjusts replicas asynchronously; allow time for metrics collection and scheduling.

## Generate load in a lab

The following example is for a disposable cluster where the `php-apache` Service is available:

```bash
kubectl run load-generator --rm -it --restart=Never --image=busybox:1.28 -- /bin/sh -c 'while sleep 0.01; do wget -q -O- http://php-apache; done'
```

Stop the load generator with `Ctrl-C` and observe the HPA and Pod count.

## Related materials

- `deploy.yaml` — workload example.
- `K8s Autoscaling concepts.pdf` — supplementary notes.
- [Horizontal Pod Autoscaling walkthrough](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale-walkthrough/)
