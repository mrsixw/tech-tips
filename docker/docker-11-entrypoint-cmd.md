# 11 - Docker: make `ENTRYPOINT` the tool, `CMD` the default

Use exec-form `ENTRYPOINT` for the executable, then `CMD` for its default arguments:

```dockerfile
FROM python:3.14.11-slim
WORKDIR /srv
COPY site/ /srv/
STOPSIGNAL SIGINT
ENTRYPOINT ["python", "-m", "http.server"]
CMD ["8000", "--directory", "/srv"]
```

Run the image as-is to serve `site/` on port 8000. Add a command-line argument to `docker run` to replace the `CMD` defaults while keeping the `ENTRYPOINT`. Exec form avoids a shell wrapper, so the server receives the configured stop signal directly; the app still needs to handle that signal for a graceful shutdown.

## Sources

- [Dockerfile reference — `ENTRYPOINT`](https://docs.docker.com/reference/dockerfile/#entrypoint) — checked 15 Dec 2026.
- [Dockerfile reference — `CMD`](https://docs.docker.com/reference/dockerfile/#cmd) and [`STOPSIGNAL`](https://docs.docker.com/reference/dockerfile/#stopsignal) — checked 15 Dec 2026.
- [Python versions](https://www.python.org/doc/versions/) and [Docker Official Image tags for `python`](https://hub.docker.com/_/python) — Python 3.14.11 and `3.14.11-slim` are public; checked 15 Dec 2026.
- [Docker Engine 29 release notes](https://docs.docker.com/engine/release-notes/29/) — public Engine 29.10.2, released 10 Dec 2026; availability checked 15 Dec 2026.
