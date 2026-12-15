# 5 - Docker: mount build secrets; don’t bake them in

Need a token during a build? Don’t pass it through `ARG` or `ENV`. Use a BuildKit secret mount instead:

```dockerfile
# syntax=docker/dockerfile:1
FROM alpine
RUN --mount=type=secret,id=API_TOKEN,env=API_TOKEN some-command
```

Then provide the secret from the build environment:

```sh
docker build --secret id=API_TOKEN,env=API_TOKEN .
```

The secret is available only to that `RUN` instruction and isn’t baked into the final image. Keep the actual value out of the Dockerfile, shell history, and build logs.

## Sources

- [Docker: Build secrets](https://docs.docker.com/build/building/secrets/) — secret mounts and CLI options; checked 15 Dec 2026.
- [Dockerfile reference — `RUN --mount=type=secret`](https://docs.docker.com/reference/dockerfile/#run---mounttypesecret) — BuildKit frontend `docker/dockerfile:1`; checked 15 Dec 2026.
- [Docker Engine 29 release notes](https://docs.docker.com/engine/release-notes/29/) — public Engine 29.10.2, released 10 Dec 2026; availability checked 15 Dec 2026.
