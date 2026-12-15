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

The first mount keeps Go’s compiler cache; the second keeps downloaded modules. These caches speed up rebuilds without becoming image layers, but they live on the BuildKit builder. An ephemeral CI builder starts empty unless it uses a persistent builder or a cache-mount persistence workaround. `--cache-to` and `--cache-from` export and import layer cache, not cache-mount contents. These mounts are a speed-up, not a correctness guarantee: the build must still work when they’re empty.

## Sources

- [Dockerfile reference — cache mount](https://docs.docker.com/reference/dockerfile/#run---mounttypecache) — checked 15 Dec 2026.
- [Docker: Cache optimization](https://docs.docker.com/build/cache/optimize/) — checked 15 Dec 2026.
- [Docker: Cache management with GitHub Actions](https://docs.docker.com/build/ci/github-actions/cache/) — cache mounts need a workaround on fresh GitHub-hosted builders; checked 15 Dec 2026.
- [Go 1.27.5 release history](https://go.dev/doc/devel/release) and [Docker Official Image tags for `golang`](https://hub.docker.com/_/golang) — public toolchain and image; checked 15 Dec 2026.
