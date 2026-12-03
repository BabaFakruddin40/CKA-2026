# Day 13: Container Health Probes

Probes let the kubelet determine whether a container has started, is healthy, and is ready to receive traffic.

## Probe types

| Probe | Question answered | Typical action on failure |
|---|---|---|
| Startup | Has the application finished starting? | The kubelet continues retrying; after the failure threshold, the container is restarted. Startup probes gate liveness and readiness probes until successful. |
| Liveness | Should the container be restarted? | After the configured consecutive failures, the kubelet restarts the container. |
| Readiness | Should the Pod receive Service traffic? | The Pod is marked not ready and is removed from matching Service endpoints while unready. |

A liveness probe does not wait for readiness to succeed unless a startup probe is configured to gate both. Use a startup probe for slow-starting applications rather than setting an excessively aggressive liveness check.

## Probe mechanisms

Kubernetes supports HTTP GET, TCP socket, and command execution probes. Choose a check that measures the intended condition and does not create excessive load.

## Important settings

- `initialDelaySeconds`: wait before the first probe; a startup probe may be a better fit for variable startup times.
- `periodSeconds`: interval between checks.
- `timeoutSeconds`: time allowed for an individual check.
- `failureThreshold`: consecutive failures before the probe is considered failed.
- `successThreshold`: consecutive successes needed to recover; must be `1` for startup and liveness probes.
- `terminationGracePeriodSeconds`: optional grace period used for termination after a failed liveness or startup probe.

## Inspect probes and events

```bash
kubectl describe pod POD_NAME
kubectl get pods
kubectl get events --sort-by=.metadata.creationTimestamp
```

## Related manifests

This directory contains examples of command, HTTP, and TCP-based probes: `exec-liveness.yaml`, `http-liveness.yaml`, and `tcp-liveness-readiness.yaml`.
