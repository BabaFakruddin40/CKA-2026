# Day 5: Kubernetes Services

A Service provides a stable network endpoint for accessing a changing set of Pods. Services commonly select Pods by labels and distribute connections across eligible endpoints.

## Service types

| Type | Typical reachability | Behavior and use |
|---|---|---|
| `ClusterIP` | Inside the cluster | Default type; stable virtual IP and DNS name for internal clients. |
| `NodePort` | Through a node IP and allocated port | Exposes a port on cluster nodes; often useful for labs or as a building block. |
| `LoadBalancer` | Through an external load balancer when supported | Requests an external load balancer from the cluster's provider or implementation. |
| `ExternalName` | DNS name inside the cluster | Returns a CNAME to an external DNS name; it does not proxy traffic or select Pods. |
| Headless | DNS discovery inside the cluster | Set `clusterIP: None`; DNS returns endpoint addresses instead of a virtual IP. Useful for direct Pod discovery. |

A headless Service is a configuration of a Service, not a distinct `spec.type` value. Service traffic distribution and external access depend on cluster networking and provider configuration.

## Example: ClusterIP Service

The selector must match labels on the target Pods. `port` is the Service port; `targetPort` is the container port.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  type: ClusterIP
  selector:
    app: web
  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: 8080
```

## Inspect Services and endpoints

```bash
kubectl get services
kubectl get svc -o wide
kubectl describe service web
kubectl get endpointslices -l kubernetes.io/service-name=web
```

If a Service has no endpoints, compare its selector with the labels on ready Pods:

```bash
kubectl get pods --show-labels
```

## Practice

Review `clusterip.yaml`, `nodeport.yaml`, and `lb.yaml`. Apply an example only in a cluster appropriate for that Service type, then inspect its assigned IP, ports, and EndpointSlices. A `LoadBalancer` may remain pending in local clusters without a load-balancer implementation.

## Related files

- `clusterip.yaml`, `nodeport.yaml`, `lb.yaml` — Service examples.
- `kind.yaml` — kind cluster configuration.
- `K8s services.pdf` — supplementary material.
