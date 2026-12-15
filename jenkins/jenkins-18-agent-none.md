# 18 - Jenkins: start with `agent none` for stage-by-stage runners

When different stages need different runners—or a pause needs no runner—try `agent none` at the top of a Declarative Pipeline, then choose an agent per stage:

```groovy
pipeline {
    agent none
    stages {
        stage('Build') {
            agent { label 'linux-builder' }
            steps { sh './build.sh' }
        }
    }
}
```

This avoids holding one executor for the whole run. With `agent none`, every stage that needs an executor must declare its own `agent`.

## Sources

- [Jenkins: Pipeline syntax — agent](https://www.jenkins.io/doc/book/pipeline/syntax/#agent) — checked 15 Dec 2026.
- [Pipeline: Declarative plugin](https://plugins.jenkins.io/pipeline-model-definition/) — public release 2.2296.vdf475b_647b_d8; requires Jenkins 2.504.3 for that release; availability checked 15 Dec 2026.
