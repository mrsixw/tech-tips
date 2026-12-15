# 10 - Docker: give your package manager a BuildKit cache

BuildKit’s cache mount keeps reusable downloads between builds without adding them to the image layer:

```dockerfile
# syntax=docker/dockerfile:1
FROM golang:1.24
WORKDIR /src
COPY . .
RUN --mount=type=cache,target=/root/.cache/go-build \
    go build -o /tmp/app ./...
```

The cache is a speed-up, not a correctness guarantee: builds must still work if it’s empty. Package managers and compilers often have a cache directory that’s a good mount target.

## Sources

- [Dockerfile reference — cache mount](https://docs.docker.com/reference/dockerfile/#run---mounttypecache) — checked 15 Dec 2026.
- [Docker: Cache optimization](https://docs.docker.com/build/cache/optimize/) — BuildKit in Docker Engine 29.8.1; availability checked 15 Dec 2026.
