# Day 3: Pods and kubectl Basics

A Pod is the smallest deployable Kubernetes object. This lesson practices creating a Pod imperatively and declaratively, inspecting it, and troubleshooting basic issues.

## Create a Pod imperatively

```bash
kubectl run nginx-pod --image=nginx
kubectl get pods
```

## Generate and apply a manifest

Use `--dry-run=client` to print a starting manifest without creating the resource:

```bash
kubectl run nginx-pod --image=nginx --dry-run=client -o yaml
kubectl run nginx-pod --image=nginx --dry-run=client -o yaml > pod.yaml
kubectl apply -f pod.yaml
```

To generate JSON instead, use `-o json` and give the output file a `.json` extension.

## Inspect and troubleshoot

```bash
kubectl get pods -o wide
kubectl get pods --show-labels
kubectl describe pod nginx-pod
kubectl logs nginx-pod
kubectl get events --sort-by=.metadata.creationTimestamp
```

Run a command inside a container (use `sh` if `bash` is not installed):

```bash
kubectl exec -it nginx-pod -- sh
```

`kubectl edit` opens a live resource for editing. For repeatable changes, prefer editing the manifest and applying it again.

## Delete and explore the API

```bash
kubectl delete pod nginx-pod
kubectl explain pod
kubectl explain pod.spec.containers
```

## Practice

Create a Pod from a manifest, confirm its status and node, inspect its labels and events, then delete it. In real applications, use a controller such as a Deployment when you need Pods to be recreated after failure.

## Related manifests

See the Pod examples in this directory, including `pod.yaml`, `pod-new.yaml`, `pod_new.yaml`, and `pod-redis.yaml`.
