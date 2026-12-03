# Day 4: Deployments and Workload Controllers

This lesson covers Deployments, ReplicaSets, and the older ReplicationController. A Deployment is the usual choice for managing stateless application replicas and rolling updates.

## How they relate

- **Deployment** manages ReplicaSets and provides declarative updates and rollout history.
- **ReplicaSet** maintains a desired number of matching Pods. It is normally managed by a Deployment.
- **ReplicationController** is a legacy controller with similar replica-maintenance behavior; prefer Deployments and ReplicaSets for new workloads.

A Deployment selector identifies the Pods it manages. The selector is immutable after creation, so choose stable labels before applying the resource. If the selector is wrong, create a corrected Deployment (or deliberately delete and recreate the existing one after considering its impact).

## Common commands

```bash
kubectl create deployment nginx-deploy --image=nginx
kubectl get deployments,replicasets,pods
kubectl scale deployment/nginx-deploy --replicas=3
kubectl rollout status deployment/nginx-deploy
kubectl rollout history deployment/nginx-deploy
kubectl rollout undo deployment/nginx-deploy
```

Generate a manifest to customize before applying:

```bash
kubectl create deployment nginx-deploy --image=nginx --dry-run=client -o yaml > deployment.yaml
kubectl apply -f deployment.yaml
```

Scale a ReplicaSet directly only for practice or when there is a specific reason; scaling the Deployment is generally preferred because it owns the ReplicaSet.

## Troubleshooting

```bash
kubectl describe deployment nginx-deploy
kubectl get events --sort-by=.metadata.creationTimestamp
kubectl get pods --show-labels
```

Check the Deployment's selector against the Pod template labels and inspect rollout events when replicas are not ready.

## Related manifests

This directory contains Deployment and controller examples such as `deploy.yaml`, `deployment.yaml`, `Deploy_lab.yaml`, `rc.yaml`, and `rs.yaml`.

## Reference

See the [kubectl quick reference](https://kubernetes.io/docs/reference/kubectl/quick-reference/).
