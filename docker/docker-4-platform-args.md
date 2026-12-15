# 4 - Docker: build for one platform, ship for another

BuildKit provides platform arguments such as `BUILDPLATFORM`, `TARGETOS`, and `TARGETARCH`. They’re useful when a compiler should run on the builder’s platform but produce a binary for the target platform:

```dockerfile
# syntax=docker/dockerfile:1
FROM --platform=$BUILDPLATFORM golang:1.24 AS build
ARG TARGETOS
ARG TARGETARCH
RUN mkdir -p /out && GOOS=$TARGETOS GOARCH=$TARGETARCH go build -o /out/app ./...
```

`BUILDPLATFORM` chooses the builder’s platform; `TARGETOS` and `TARGETARCH` describe the image target. Predefined arguments are global, so declare the target arguments inside a stage before using them there.

Choose the target when building, for example: `docker build --platform linux/arm64 .`.

## Sources

- [Docker: Build variables — multi-platform build arguments](https://docs.docker.com/build/building/variables/#multi-platform-build-arguments) — checked 15 Dec 2026.
- [Dockerfile reference](https://docs.docker.com/reference/dockerfile/) — BuildKit frontend `docker/dockerfile:1`; Docker Engine 29.8.1 publicly released; availability checked 15 Dec 2026.
