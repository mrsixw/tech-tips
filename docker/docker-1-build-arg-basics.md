# 1 - Docker: pass build-time choices with `ARG`

The syntax is `ARG <name>[=<default>]`. It gives a Dockerfile a value you can set when building the image:

```dockerfile
FROM alpine:3.25
ARG APP_MODE=demo
RUN echo "Building in $APP_MODE mode"
```

Override the default with `docker build --progress=plain --build-arg APP_MODE=check .` to see the `RUN` output. Build arguments are for the build; they do not automatically become environment variables in the finished container.

For the full instruction syntax and its scope rules, keep the [Dockerfile `ARG` reference](https://docs.docker.com/reference/dockerfile/#arg) handy.

## Sources

- [Docker: Build variables](https://docs.docker.com/build/building/variables/) — `ARG` and `--build-arg`; checked 15 Dec 2026.
- [Dockerfile reference](https://docs.docker.com/reference/dockerfile/#arg) — Dockerfile frontend `docker/dockerfile:1`; checked 15 Dec 2026.
- [Docker Official Image tags for `alpine`](https://hub.docker.com/_/alpine) — public `3.25` image tag; checked 15 Dec 2026.
