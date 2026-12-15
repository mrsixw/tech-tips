# Kubernetes: Labels are tags; selectors are the search

Labels add useful tags to objects. Selectors find the objects carrying those tags. A Service uses its selector to decide which pods receive traffic.

```yaml
# Pod labels (in a Deployment: spec.template.metadata.labels)
metadata:
  labels:
    app: demo
    tier: web
```

```yaml
# Service selector
spec:
  selector:
    app: demo
    tier: web
```

Both selector entries must match the pod labels, and a Service selects pods in its own namespace. If the Service is in namespace `workshop`, check that namespace with `kubectl get pods -n workshop -l app=demo,tier=web`. A typo in one tag can leave a Service with no endpoints, so compare labels and selectors when traffic mysteriously goes nowhere.

**Sources:** [Kubernetes labels and selectors](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/), [Kubernetes Services](https://kubernetes.io/docs/concepts/services-networking/service/), [Kubernetes releases](https://kubernetes.io/releases/). Availability checked 15 December 2026; Kubernetes 1.37.4.
