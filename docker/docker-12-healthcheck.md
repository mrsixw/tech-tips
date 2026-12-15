# 12 - Docker: report whether the container is healthy

A running process isn’t always a ready process. `HEALTHCHECK` lets Docker run a probe and record the container’s health status:

```dockerfile
HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
  CMD curl --fail --silent --show-error http://127.0.0.1:8080/ || exit 1
```

Use an endpoint that reflects whether your app can really serve work, and include the probe tool in the image. Docker records the health result; your orchestrator or monitoring setup decides what action to take with it.

## Sources

- [Dockerfile reference — `HEALTHCHECK`](https://docs.docker.com/reference/dockerfile/#healthcheck) — checked 15 Dec 2026.
- [Docker Engine 29 release notes](https://docs.docker.com/engine/release-notes/29/) — public Engine 29.10.2, released 10 Dec 2026; availability checked 15 Dec 2026.
