# Kubernetes Services

A Kubernetes **Service** provides a stable network endpoint for accessing Pods. Pods are ephemeral, while Services offer stable DNS names and virtual IPs.

## Service types

| Type | Internal access | External access | Load balancing | Use case |
|---|---:|---:|---:|---|
| ClusterIP | Yes | No | Yes | Internal communication |
| NodePort | Yes | Yes, via `NodeIP:NodePort` | Basic | Development or simple external access |
| LoadBalancer | Yes | Yes, via cloud load balancer | Yes | Production workloads |
| ExternalName | No | Yes, via DNS CNAME | No | Referencing external resources |
| Headless | Yes | No | Direct Pod access | Stateful applications |

> The Kubernetes-supported Service types are ClusterIP, NodePort, LoadBalancer, and ExternalName. A Service becomes headless by setting `clusterIP: None`; it is not a separate Service type.

## ClusterIP

Exposes the Service only inside the cluster:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: backend
spec:
  selector:
    app: backend
  ports:
    - protocol: TCP
      port: 80
      targetPort: 8080
```

## NodePort

Exposes the Service on a port in the range `30000–32767` on every node:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: frontend
spec:
  type: NodePort
  selector:
    app: frontend
  ports:
    - port: 80
      targetPort: 8080
      nodePort: 30080
```

## LoadBalancer

Requests an external load balancer from a supported cloud provider:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: frontend
spec:
  type: LoadBalancer
  selector:
    app: frontend
  ports:
    - port: 80
      targetPort: 8080
```

## ExternalName

Maps a Service to an external DNS name:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: database
spec:
  type: ExternalName
  externalName: database.example.com
```

## Headless Service

A headless Service returns Pod IP addresses through DNS instead of a virtual Service IP:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: database
spec:
  clusterIP: None
  selector:
    app: database
  ports:
    - port: 5432
```

## Useful commands

```bash
kubectl get services
kubectl get svc
kubectl describe service backend
kubectl get endpoints backend
kubectl get pods -o wide
kubectl run test --rm -it --image=curlimages/curl -- sh
```

## Key concepts

- `port` is the port exposed by the Service.
- `targetPort` is the port on the Pod.
- `nodePort` is the port exposed by nodes for a NodePort Service.
- A selector associates a Service with matching Pod labels.
- DNS commonly uses the format `service-name.namespace.svc.cluster.local`.
- For production internet traffic, prefer an **Ingress** or managed **LoadBalancer** Service depending on the requirements.
