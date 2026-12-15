# Kubernetes: Ready and alive mean different things

A pod can be alive but not ready to serve traffic. Kubernetes probes let you say which is which:

```yaml
# Inside spec.containers[]
readinessProbe:
  httpGet:
    path: /ready
    port: 8080
livenessProbe:
  httpGet:
    path: /health
    port: 8080
```

When readiness fails, the pod is removed from Service traffic until it recovers. When liveness fails repeatedly, Kubernetes restarts the container. Make `/health` check whether the process can continue; it should not fail just because a downstream service is briefly unavailable. Let `/ready` check whether this instance can serve requests. For slow starts, add a startup probe so the other probes wait until initialization finishes.

**Sources:** [Kubernetes probe guide](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/), [Kubernetes releases](https://kubernetes.io/releases/). Availability checked 15 December 2026; Kubernetes 1.37.4.
