# 19 - Jenkins: count agent wait time in a stage timeout

A stage-level `timeout` starts before Jenkins allocates that stage’s agent. So a busy queue uses up some of the timeout before your build command even starts.

```groovy
stage('Test') {
    agent { label 'linux-builder' }
    options { timeout(time: 20, unit: 'MINUTES') }
    steps { sh './run-tests.sh' }
}
```

Allow for both agent startup and the work itself. A top-level Pipeline timeout has different timing: Jenkins allocates the top-level agent first, then starts that clock.

## Sources

- [Jenkins: Pipeline syntax — differences between top-level and stage-level agents](https://www.jenkins.io/doc/book/pipeline/syntax/#differences-between-top-level-and-stage-level-agents) — checked 15 Dec 2026.
- [Pipeline: Declarative plugin](https://plugins.jenkins.io/pipeline-model-definition/) — public release 2.2296.vdf475b_647b_d8; requires Jenkins 2.504.3 for that release; availability checked 15 Dec 2026.
