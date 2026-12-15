# 10 - Docker: cache Go builds and module downloads

BuildKit’s cache mount keeps reusable downloads between builds without adding them to the image layer:

```dockerfile
# syntax=docker/dockerfile:1
FROM golang:1.27.5-alpine
WORKDIR /src
COPY . .
RUN --mount=type=cache,target=/root/.cache/go-build \
    --mount=type=cache,target=/go/pkg/mod \
    go build -o /tmp/app ./cmd/app
```

The first mount keeps Go’s compiler cache; the second keeps downloaded modules. These caches speed up rebuilds without becoming image layers. They’re a speed-up, not a correctness guarantee: the build must still work when they’re empty.

## Sources

- [Dockerfile reference — cache mount](https://docs.docker.com/reference/dockerfile/#run---mounttypecache) — checked 15 Dec 2026.
- [Docker: Cache optimization](https://docs.docker.com/build/cache/optimize/) — checked 15 Dec 2026.
- [Go 1.27.5 release history](https://go.dev/doc/devel/release) and [Docker Official Image tags for `golang`](https://hub.docker.com/_/golang) — public toolchain and image; checked 15 Dec 2026.
- [Docker Engine 29 release notes](https://docs.docker.com/engine/release-notes/29/) — public Engine 29.10.2, released 10 Dec 2026; availability checked 15 Dec 2026.
