# 6 - Docker: leave the toolchain behind with multi-stage builds

Use one stage to build and a smaller one to run. Copy only the finished output into the final image:

```dockerfile
FROM golang:1.27.5-alpine AS build
WORKDIR /src
COPY . .
RUN mkdir -p /out && CGO_ENABLED=0 go build -o /out/app ./cmd/app

FROM alpine:3.25
COPY --from=build /out/app /app
ENTRYPOINT ["/app"]
```

The compiler and source stay in the `build` stage; the final image gets just the binary. Less luggage in the runtime image, fewer build tools shipped along for the ride.

## Sources

- [Docker: Multi-stage builds](https://docs.docker.com/build/building/multi-stage/) — checked 15 Dec 2026.
- [Go 1.27.5 release history](https://go.dev/doc/devel/release) and [Docker Official Image tags for `golang`](https://hub.docker.com/_/golang) — public toolchain and image; checked 15 Dec 2026.
- [Docker Engine 29 release notes](https://docs.docker.com/engine/release-notes/29/) — public Engine 29.10.2, released 10 Dec 2026; availability checked 15 Dec 2026.
