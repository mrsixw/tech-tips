# 24 - Jenkins: retry the flaky bit, not the whole Pipeline

Wrap a small operation that can safely be repeated with `retry`:

```groovy
stage('Check service') {
    steps {
        retry(3) {
            sh './check-remote-service.sh'
        }
    }
}
```

Jenkins retries the block when it throws an exception, up to the configured limit. Keep the block focused: retrying a deployment or another non-idempotent action might repeat side effects. For a bigger section, add `timeout` too, so a hung attempt does not squat on an executor forever.

## Sources

- [Jenkins: Pipeline steps — `retry`](https://www.jenkins.io/doc/pipeline/steps/workflow-basic-steps/#retry-retry-the-body-up-to-n-times) — checked 15 Dec 2026.
- [Pipeline: Basic Steps plugin](https://plugins.jenkins.io/workflow-basic-steps/) — public release 1129.v60e3c7e6654d; requires Jenkins 2.568.3 for that release; availability checked 15 Dec 2026.
- [Pipeline: Nodes and Processes plugin](https://plugins.jenkins.io/workflow-durable-task-step/) — public release 1479.v56e587f413a_7; requires Jenkins 2.479.3 for that release; availability checked 15 Dec 2026.
