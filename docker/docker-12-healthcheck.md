# 12 - Docker: report whether the container is healthy

A running process isn’t always a ready process. `HEALTHCHECK` lets Docker run a probe and record the container’s health status:

```dockerfile
HEALTHCHECK --interval=30s --timeout=3s --start-period=30s --retries=3 \
  CMD curl --fail --silent --show-error http://127.0.0.1:8080/ || exit 1
```

Use an endpoint that reflects whether your app can really serve work, and include the probe tool in the image. `--start-period` gives a slow-starting app time to come up before failed probes count toward its retry limit. Docker records the health result. Kubernetes needs its own [liveness and readiness probes](https://kubernetes.io/docs/concepts/workloads/pods/probes/); this Dockerfile instruction doesn’t configure them.

## Sources

- [Dockerfile reference — `HEALTHCHECK`](https://docs.docker.com/reference/dockerfile/#healthcheck) — checked 15 Dec 2026.
- [Kubernetes: Liveness, Readiness, and Startup Probes](https://kubernetes.io/docs/concepts/workloads/pods/probes/) — checked 15 Dec 2026.
