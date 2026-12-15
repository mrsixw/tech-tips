# 4 - Jenkins Shared Libraries: give helper classes a home in `src/`

When a helper needs a proper class, tuck it into the Shared Library’s `src/` tree.

Use the package name as the directory path:

```text
src/org/example/pipeline/Greeting.groovy
```

Then import the class in your Jenkinsfile:

```groovy
@Library('build-tools@v1')
import org.example.pipeline.Greeting
```

`src/` is added to the Pipeline classpath, so the normal Groovy package structure applies. Keep orchestration in the Jenkinsfile or a `vars/` helper; use `src/` for reusable classes and logic.

Keep a helper class focused on ordinary Groovy logic. Pipeline steps such as `echo` belong in the Jenkinsfile or a global variable, unless you deliberately pass the Pipeline script context into the class.

For example, a pure helper can return a message:

```groovy
package org.example.pipeline

class Greeting implements Serializable {
    String message(String team) { "Hello, ${team}!" }
}
```

Then call it from a Pipeline step:

```groovy
node {
    echo new Greeting().message('build team')
}
```

## Sources

- [Jenkins: Extending with Shared Libraries](https://www.jenkins.io/doc/book/pipeline/shared-libraries/) — checked 15 Dec 2026.
- [Pipeline: Groovy Libraries plugin](https://plugins.jenkins.io/pipeline-groovy-lib/) — public plugin; release 822.vc95f70dea_db_7 requires Jenkins 2.555.1 for that release; checked 15 Dec 2026.
