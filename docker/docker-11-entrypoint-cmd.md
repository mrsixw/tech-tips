# 11 - Docker: make `ENTRYPOINT` the tool, `CMD` the default

Use exec-form `ENTRYPOINT` for the executable, then `CMD` for its default arguments:

```dockerfile
FROM python:3.14.11-slim
WORKDIR /srv
COPY site/ /srv/
STOPSIGNAL SIGINT
ENTRYPOINT ["python", "-m", "http.server", "--directory", "/srv"]
CMD ["8000"]
```

Put an `index.html` in `site/`, then build the image. For a local demo, publish the port with `docker run --rm -p 8000:8000 <image>`. Add a command-line argument to replace the `CMD` defaults while keeping the `ENTRYPOINT`, and publish the matching port: `docker run --rm -p 9000:9000 <image> 9000`. Here, the fixed `--directory /srv` option stays in `ENTRYPOINT`, so it survives the override. This Python server is for demos, not production. Exec form avoids a shell wrapper, so the server receives the configured stop signal directly; the app still needs to handle that signal for a graceful shutdown.

## Sources

- [Dockerfile reference — `ENTRYPOINT`](https://docs.docker.com/reference/dockerfile/#entrypoint) — checked 15 Dec 2026.
- [Dockerfile reference — `CMD`](https://docs.docker.com/reference/dockerfile/#cmd) and [`STOPSIGNAL`](https://docs.docker.com/reference/dockerfile/#stopsignal) — checked 15 Dec 2026.
- [Python versions](https://www.python.org/doc/versions/) and [Docker Official Image tags for `python`](https://hub.docker.com/_/python) — Python 3.14.11 and `3.14.11-slim` are public; checked 15 Dec 2026.
