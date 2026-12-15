# 4 - Docker: build for one platform, ship for another

BuildKit provides platform arguments such as `BUILDPLATFORM`, `TARGETOS`, and `TARGETARCH`. They’re useful when a compiler should run on the builder’s platform but produce a binary for the target platform:

```dockerfile
# syntax=docker/dockerfile:1
FROM --platform=$BUILDPLATFORM golang:1.27.5-alpine AS build
ARG TARGETOS
ARG TARGETARCH
WORKDIR /src
COPY . .
RUN mkdir -p /out && CGO_ENABLED=0 GOOS=$TARGETOS GOARCH=$TARGETARCH go build -o /out/app ./cmd/app

FROM alpine:3.25
COPY --from=build /out/app /app
ENTRYPOINT ["/app"]
```

`BUILDPLATFORM` chooses the builder’s platform; `TARGETOS` and `TARGETARCH` describe the image target. Predefined arguments are global, so declare the target arguments inside a stage before using them there.

Choose the target when building, for example: `docker build --platform linux/arm64 .`.

## Sources

- [Docker: Build variables — multi-platform build arguments](https://docs.docker.com/build/building/variables/#multi-platform-build-arguments) — checked 15 Dec 2026.
- [Dockerfile reference](https://docs.docker.com/reference/dockerfile/) — BuildKit frontend `docker/dockerfile:1`; checked 15 Dec 2026.
- [Go 1.27.5 release history](https://go.dev/doc/devel/release) and [Docker Official Image tags for `golang`](https://hub.docker.com/_/golang) — public toolchain and image; checked 15 Dec 2026.
- [Docker Engine 29 release notes](https://docs.docker.com/engine/release-notes/29/) — public Engine 29.10.2, released 10 Dec 2026; availability checked 15 Dec 2026.
