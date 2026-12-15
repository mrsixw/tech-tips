# 11 - Docker: make `ENTRYPOINT` the tool, `CMD` the default

Use exec-form `ENTRYPOINT` for the executable, then `CMD` for its default arguments:

```dockerfile
FROM python:3.13-slim
ENTRYPOINT ["python", "-m", "http.server"]
CMD ["8000"]
```

Run the image as-is to use port 8000. Add a command-line argument to `docker run` to replace the `CMD` defaults while keeping the `ENTRYPOINT`. The exec form also lets the process receive container signals directly, which makes shutdown behave more politely.

## Sources

- [Dockerfile reference — `ENTRYPOINT`](https://docs.docker.com/reference/dockerfile/#entrypoint) — checked 15 Dec 2026.
- [Dockerfile reference — `CMD`](https://docs.docker.com/reference/dockerfile/#cmd) — Docker Engine 29.8.1 publicly released; availability checked 15 Dec 2026.
