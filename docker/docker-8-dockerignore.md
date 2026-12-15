# 8 - Docker: tidy the build context with `.dockerignore`

Docker sends a build context to the builder. Keep bulky or sensitive leftovers out of that context with a `.dockerignore` file:

```text
.git
node_modules
coverage
.env
```

Patterns are matched from the context root. This can speed up builds and stops excluded files from being available to `COPY` or `ADD`. It’s a tidy packing list, not a secret manager—don’t put credentials in the context in the first place.

## Sources

- [Docker: Build context — `.dockerignore` files](https://docs.docker.com/build/concepts/context/#dockerignore-files) — checked 15 Dec 2026.
- [Docker Engine 29 release notes](https://docs.docker.com/engine/release-notes/29/) — public Engine 29.10.2, released 10 Dec 2026; availability checked 15 Dec 2026.
