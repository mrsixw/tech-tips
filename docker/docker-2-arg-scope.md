# 2 - Docker: an `ARG` before `FROM` has a narrow scope

An `ARG` before the first `FROM` can parameterize the base image, but it isn’t automatically available inside the stage:

```dockerfile
ARG BASE_TAG=3.23
FROM alpine:${BASE_TAG}

ARG BASE_TAG
RUN echo "This stage is based on Alpine $BASE_TAG"
```

The second `ARG` brings the value into the stage. From that line, it’s available through the rest of the stage and inherited by stages based on it. An `ENV` with the same name takes precedence. Think of the first `ARG` as a note for choosing the stage’s starting point; redeclare it when you need it inside.

## Sources

- [Docker: Build variables — scope](https://docs.docker.com/build/building/variables/#scope) — checked 15 Dec 2026.
- [Docker Engine 29 release notes](https://docs.docker.com/engine/release-notes/29/) — public Engine 29.10.2, released 10 Dec 2026; availability checked 15 Dec 2026.
