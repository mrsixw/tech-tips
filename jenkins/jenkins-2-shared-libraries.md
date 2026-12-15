# 2 - Jenkins Shared Libraries: stop copy-pasting that pipeline

Got the same useful pipeline helper in three Jenkinsfiles? Give it one home and let each pipeline reuse it.

A Jenkins Shared Library keeps reusable Pipeline code in a separate source repository. The Pipeline: Groovy Libraries plugin loads it into your job.

For example, put this in `vars/cheer.groovy` in your library:

```groovy
def call(String team) {
    echo "Hello, ${team}!"
}
```

Then a Jenkinsfile can use it:

```groovy
@Library('build-tools@v1') _

pipeline {
    agent any

    stages {
        stage('Say hello') {
            steps {
                script {
                    cheer('build team')
                }
            }
        }
    }
}
```

Here, `build-tools` is the library name configured in Jenkins, and `v1` is an example tag (the SCM can also use a branch or commit). The trailing `_` is a placeholder: it lets `@Library` load global variables without an `import`. `cheer` comes from the filename `cheer.groovy`; its `call` method lets you use it like a step. The `script` block is needed here because this is a global-variable call inside Declarative Pipeline.

Shared Libraries are handy for pipeline patterns you want to reuse and maintain in one place. Keep each helper focused, though: a tiny shared step is easier to understand than a library that tries to run the whole show.

For more on the library layout and loading options, see [Jenkins: Extending with Shared Libraries](https://www.jenkins.io/doc/book/pipeline/shared-libraries/).

## Sources

- [Jenkins: Extending with Shared Libraries](https://www.jenkins.io/doc/book/pipeline/shared-libraries/) — checked 15 Dec 2026.
- [Pipeline: Groovy Libraries plugin](https://plugins.jenkins.io/pipeline-groovy-lib/) — public plugin; its recently listed release 822.vc95f70dea_db_7 requires Jenkins 2.555.1. That is the requirement for this release, not for Shared Libraries generally; checked 15 Dec 2026.
