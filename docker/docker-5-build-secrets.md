# 5 - Docker: mount build secrets; don’t bake them in

Need a token during a build? Don’t pass it through `ARG` or `ENV`. Use a BuildKit secret mount instead:

```dockerfile
# syntax=docker/dockerfile:1
FROM alpine:3.25
RUN --mount=type=secret,id=API_TOKEN,env=API_TOKEN,required=true some-command
```

Then provide the secret from the build environment:

```sh
docker build --secret id=API_TOKEN,env=API_TOKEN .
```

The secret is available only to that `RUN` instruction and isn’t baked into the final image. Keep the actual value out of the Dockerfile, shell history, and build logs.

## Sources

- [Docker: Build secrets](https://docs.docker.com/build/building/secrets/) — secret mounts and CLI options; checked 15 Dec 2026.
- [Dockerfile reference — `RUN --mount=type=secret`](https://docs.docker.com/reference/dockerfile/#run---mounttypesecret) — BuildKit frontend `docker/dockerfile:1`; checked 15 Dec 2026.
- [Docker Official Image tags for `alpine`](https://hub.docker.com/_/alpine) — public `3.25` image tag; checked 15 Dec 2026.
