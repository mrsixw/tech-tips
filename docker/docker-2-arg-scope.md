# 2 - Docker: an `ARG` before `FROM` has a narrow scope

An `ARG` before the first `FROM` can parameterize the base image, but it isn’t automatically available inside the stage:

```dockerfile
ARG BASE_TAG=3.25
FROM alpine:${BASE_TAG}

ARG BASE_TAG
RUN echo "This stage is based on Alpine $BASE_TAG"
```

The second `ARG` brings the value into the stage. From that line, it’s available through the rest of the stage and inherited by stages based on it. An `ENV` with the same name takes precedence. Think of the first `ARG` as a note for choosing the stage’s starting point; redeclare it when you need it inside.

Add `--progress=plain` to `docker build` when you want to see the `RUN echo` output.

## Sources

- [Docker: Build variables — scoping](https://docs.docker.com/build/building/variables/#scoping) — checked 15 Dec 2026.
- [Docker Official Image tags for `alpine`](https://hub.docker.com/_/alpine) — public `3.25` image tag; checked 15 Dec 2026.
