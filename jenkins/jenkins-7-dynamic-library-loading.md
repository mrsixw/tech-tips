# 7 - Jenkins Shared Libraries: load one on the fly with `library()`

Most libraries load before the Pipeline starts. The `library` step can load a configured library later, while the build is running.

```groovy
node {
    library 'build-tools@v1'
    cheer('build team')
}
```

That’s useful when the library choice depends on runtime information. There’s a trade-off: the script has already compiled, so you can use loaded `vars/` globals, but you cannot statically import `src/` classes as if they had been present from the beginning.

Use `@Library` for compile-time class imports; use `library()` when you need dynamic loading.

## Sources

- [Jenkins: Extending with Shared Libraries](https://www.jenkins.io/doc/book/pipeline/shared-libraries/) — dynamic loading behavior; checked 15 Dec 2026.
- [Pipeline: Groovy Libraries plugin](https://plugins.jenkins.io/pipeline-groovy-lib/) — public plugin; release 822.vc95f70dea_db_7 requires Jenkins 2.555.1 for that release; checked 15 Dec 2026.
