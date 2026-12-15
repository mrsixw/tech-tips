# 3 - Jenkins Shared Libraries: turn `vars/` into your own steps

Want a reusable Pipeline helper that reads like a built-in step? Put it in `vars/`.

Create `vars/cheer.groovy` in a Shared Library:

```groovy
def call(String team) {
    echo "Hello, ${team}!"
}
```

The filename becomes the global name, so a consumer can call `cheer('build team')`. The `call` method makes the helper behave like a Pipeline step. Use a valid Groovy identifier as the filename basename—conventionally lower-case or camelCased, without hyphens. Keep shared globals stateless so build behavior does not depend on mutable state between calls.

Think of `vars/` as the library’s friendly front desk: a small, clear entry point for a reusable bit of pipeline work.

## Sources

- [Jenkins: Extending with Shared Libraries](https://www.jenkins.io/doc/book/pipeline/shared-libraries/) — checked 15 Dec 2026.
- [Pipeline: Groovy Libraries plugin](https://plugins.jenkins.io/pipeline-groovy-lib/) — public plugin; release 822.vc95f70dea_db_7 requires Jenkins 2.555.1 for that release; checked 15 Dec 2026.
