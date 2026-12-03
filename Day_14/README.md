# Day 14: ConfigMaps and Secrets

ConfigMaps and Secrets let you provide configuration separately from a container image. They can be consumed as environment variables, command arguments, or mounted files.

## ConfigMaps

A ConfigMap stores non-confidential configuration as key-value data. Its `data` field contains UTF-8 strings; `binaryData` is for binary data encoded as base64. ConfigMaps are limited in size (commonly 1 MiB per object) and are not intended for large files.

## Secrets

A Secret is intended for small amounts of sensitive data such as credentials or tokens. Values in a Secret manifest are often base64-encoded, which is **not encryption**. Restrict access with RBAC and use appropriate encryption-at-rest and secret-management controls for your cluster.

## Example commands

```bash
kubectl create configmap app-config --from-literal=LOG_LEVEL=info
kubectl create secret generic app-credentials --from-literal=username=example
kubectl get configmaps
kubectl get secrets
kubectl describe configmap app-config
```

Avoid entering real secrets directly into shell commands or committing them to Git. Use a secure secret delivery workflow in real environments.

## How a Pod can consume configuration

- As environment variables.
- As command-line arguments, often by referencing environment variables.
- As files from a mounted volume.
- Through direct Kubernetes API access, with carefully scoped permissions.

Environment variables do not update in an already running process when the ConfigMap changes. Mounted ConfigMap volumes can update eventually, but the application must reload the files; `subPath` mounts do not receive automatic updates.

## Practice and references

Review `myconfigmap.yaml` and `env-configmap.yaml` and identify how each value reaches the container. See the [Kubernetes ConfigMap task](https://kubernetes.io/docs/tasks/configure-pod-container/configure-pod-configmap/).
