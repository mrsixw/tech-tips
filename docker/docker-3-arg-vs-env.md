# 3 - Docker: `ARG` builds it; `ENV` runs it

Both instructions set values, but they do different jobs:

- `ARG` is available while the image is being built.
- `ENV` is stored in the image configuration and is available in containers created from it.

```dockerfile
FROM alpine
ARG APP_MODE=demo
ENV APP_MODE=$APP_MODE
```

Here the build argument chooses the value, and `ENV` carries it into the running container. Don’t use either instruction for passwords or tokens: build arguments and environment values can surface in image metadata or history. Use a BuildKit secret mount for build-only secrets.

## Sources

- [Docker: Build variables — similarities and differences](https://docs.docker.com/build/building/variables/#similarities-and-differences) — checked 15 Dec 2026.
- [Docker: Build secrets](https://docs.docker.com/build/building/secrets/) — checked 15 Dec 2026.
- [Docker Engine 29 release notes](https://docs.docker.com/engine/release-notes/29/) — public Engine 29.10.2, released 10 Dec 2026; availability checked 15 Dec 2026.
