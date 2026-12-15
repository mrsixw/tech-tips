# 17 - Jenkins: check `when` before booking an agent

A stage’s `when` condition normally runs after Jenkins enters that stage’s agent. If the condition can skip the stage, set `beforeAgent true` so Jenkins checks first:

```groovy
stage('Build preview') {
    when {
        beforeAgent true
        branch 'main'
    }
    agent { label 'linux-builder' }
    steps { sh './build-preview.sh' }
}
```

The `branch` condition works in Multibranch Pipelines; for another job type, choose a condition it supports. Skipped stage? No agent allocation needed. Handy when agents are scarce or slow to start. This is a scheduling detail, not a security boundary: still protect sensitive agents and credentials.

## Sources

- [Jenkins: Pipeline syntax — evaluating `when` before entering the agent](https://www.jenkins.io/doc/book/pipeline/syntax/#evaluating-when-before-entering-agent-in-a-stage) — checked 15 Dec 2026.
- [Pipeline: Declarative plugin](https://plugins.jenkins.io/pipeline-model-definition/) — public release 2.2296.vdf475b_647b_d8; requires Jenkins 2.504.3 for that release; availability checked 15 Dec 2026.
