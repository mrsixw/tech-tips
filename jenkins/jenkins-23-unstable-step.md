# 23 - Jenkins: mark a build `UNSTABLE` without stopping the show

Some failures deserve a yellow light, not a full stop. The `unstable` step marks the Pipeline result and lets later steps continue:

```groovy
stage('Report') {
    steps {
        unstable('Coverage checks need a closer look')
        echo 'The remaining reporting steps still run.'
    }
}
```

Call it when your own check finds the build completed but its quality does not meet the bar—for example, a report contains warnings. Reserve `error` for work that must fail the Pipeline. A later failure can still make the overall result worse.

## Sources

- [Jenkins: Pipeline steps — `unstable`](https://www.jenkins.io/doc/pipeline/steps/workflow-basic-steps/#unstable-set-stage-result-to-unstable) — checked 15 Dec 2026.
- [Pipeline: Basic Steps plugin](https://plugins.jenkins.io/workflow-basic-steps/) — public release 1129.v60e3c7e6654d; requires Jenkins 2.568.3 for that release; availability checked 15 Dec 2026.
