# 9 - Docker: put slow-changing layers first

Docker can reuse a layer when its instruction and inputs haven’t changed. For a Node app, copy the dependency manifests and install packages before copying the rest of the source:

```dockerfile
FROM node:24-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
```

Now a change to an app file doesn’t automatically invalidate the dependency-install step. Keep the high-churn files later in the Dockerfile and the reusable layers can stay warm. Add `node_modules` to `.dockerignore` so host files don’t overwrite the clean install.

## Sources

- [Docker: Cache invalidation](https://docs.docker.com/build/cache/invalidation/) — checked 15 Dec 2026.
- [Docker Engine 29 release notes](https://docs.docker.com/engine/release-notes/29/) — public Engine 29.10.2, released 10 Dec 2026; availability checked 15 Dec 2026.
