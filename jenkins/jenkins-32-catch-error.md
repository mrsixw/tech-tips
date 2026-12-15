# 32 - Jenkins: report a soft failure and keep going

Sometimes a check should make the build visibly unhealthy without skipping the useful reporting that follows. `catchError` can mark the result and continue:

```groovy
steps {
    catchError(buildResult: 'UNSTABLE', stageResult: 'UNSTABLE', catchInterruptions: false) {
        sh './optional-check.sh'
    }
    echo 'The report and cleanup can still run.'
}
```

Reserve this for work where continuing is intentional. `catchInterruptions: false` lets a user abort or a timeout interrupt the Pipeline normally. A required test that fails should usually fail the build, not get a polite shrug.

## Sources

- [Pipeline: Basic Steps — `catchError`](https://www.jenkins.io/doc/pipeline/steps/workflow-basic-steps/) — checked 15 Dec 2026.
- [Pipeline: Basic Steps plugin](https://plugins.jenkins.io/workflow-basic-steps/) — public release 1129.v60e3c7e6654d; requires Jenkins 2.568.3; checked 15 Dec 2026.
- [Jenkins LTS changelog](https://www.jenkins.io/changelog-stable/) — public LTS 2.580.3, released 25 Nov 2026; availability checked 15 Dec 2026.
