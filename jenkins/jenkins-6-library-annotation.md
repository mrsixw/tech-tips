# 6 - Jenkins Shared Libraries: what does `@Library` actually do?

`@Library` loads a Shared Library while Jenkins is compiling the Pipeline script. That timing is useful when you want to import a class from `src/`.

```groovy
@Library('build-tools@v1')
import org.example.pipeline.Greeting

node {
    echo new Greeting().message('build team')
}
```

For a library that only exposes globals from `vars/`, the trailing `_` is the handy placeholder:

```groovy
@Library('build-tools@v1') _
```

The underscore gives the annotation something to attach to, without inventing an import.

## Sources

- [Jenkins: Extending with Shared Libraries](https://www.jenkins.io/doc/book/pipeline/shared-libraries/) — annotation timing and `_` pattern; checked 15 Dec 2026.
- [Pipeline: Groovy Libraries plugin](https://plugins.jenkins.io/pipeline-groovy-lib/) — public plugin; release 822.vc95f70dea_db_7 requires Jenkins 2.555.1 for that release; checked 15 Dec 2026.
