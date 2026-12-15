# 16 - Jenkins: let `when` skip the stages you don’t need

Declarative Pipeline’s `when` block keeps a stage out of runs where it doesn’t belong.

```groovy
stage('Publish preview') {
    when { branch 'main' }
    steps { echo 'Publishing the main branch preview' }
}
```

The `branch` condition is for Multibranch Pipelines. For other jobs, conditions such as `environment`, `expression`, or `equals` may fit better. Combine conditions with `allOf` or `anyOf` when the gate has more than one rule.

It’s a tiny bouncer at the stage door: only let the right builds through.

## Sources

- [Jenkins: Pipeline syntax — when](https://www.jenkins.io/doc/book/pipeline/syntax/#when) — checked 15 Dec 2026.
- [Pipeline: Declarative plugin](https://plugins.jenkins.io/pipeline-model-definition/) — public release 2.2296.vdf475b_647b_d8; requires Jenkins 2.504.3 for that release; availability checked 15 Dec 2026.
