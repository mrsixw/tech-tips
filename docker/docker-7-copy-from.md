# 7 - Docker: `COPY --from` can borrow from a stage or image

`COPY --from` isn’t limited to an earlier stage. It can also copy a file from an external image:

```dockerfile
FROM scratch
COPY --from=alpine:3.23 /etc/alpine-release /alpine-release
```

This is handy for importing a small, known file without making that source image part of the final image’s filesystem. You can copy from a named build stage, a local image, or an image from a registry. Pin external images according to your project’s reproducibility policy.

## Sources

- [Dockerfile reference — `COPY --from`](https://docs.docker.com/reference/dockerfile/#copy---from) — checked 15 Dec 2026.
- [Docker: Multi-stage builds](https://docs.docker.com/build/building/multi-stage/) — checked 15 Dec 2026.
- [Docker Engine 29 release notes](https://docs.docker.com/engine/release-notes/29/) — public Engine 29.10.2, released 10 Dec 2026; availability checked 15 Dec 2026.
