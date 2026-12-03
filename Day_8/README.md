# Day 8: Scheduling, Static Pods, Labels, and Selectors

The scheduler assigns unscheduled Pods to eligible nodes based on resource requests, constraints, and current cluster state. A Pod can also be assigned directly to a node, though this bypasses normal scheduler selection.

## Static Pods

A kubelet can manage static Pods from manifest files on its node. In kubeadm-based clusters, the control-plane manifests are commonly stored in `/etc/kubernetes/manifests`; the path and setup depend on the cluster distribution. The API server may show mirror Pods for these local workloads, but the kubelet is their direct manager.

## Pin a Pod to a node

Setting `spec.nodeName` assigns a Pod directly to a named node and bypasses scheduler placement decisions. Use this for targeted practice, not as the usual workload scheduling mechanism.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
spec:
  nodeName: worker-node-name
  containers:
    - name: nginx
      image: nginx
```

For production scheduling constraints, consider node selectors, node affinity, taints/tolerations, and resource requests.

## Labels and selectors

Labels are key-value metadata attached to objects. Selectors match labels and are used by controllers and Services to find relevant resources.

```bash
kubectl get pods --show-labels
kubectl get pods -l app=web
kubectl label node NODE_NAME disktype=ssd
```

## Useful commands

```bash
kubectl get pods -A -o wide
kubectl describe pod POD_NAME
kubectl get nodes --show-labels
```

## Practice

Review `pod.yaml` and the supplied diagram. Create or inspect a Pod, identify its assigned node, and use a label selector to retrieve matching Pods.
