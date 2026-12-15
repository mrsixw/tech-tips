# 24 - Jenkins: retry the flaky bit, not the whole Pipeline

Wrap a small operation that can safely be repeated with `retry`:

```groovy
stage('Check service') {
    steps {
        retry(3) {
            timeout(time: 5, unit: 'MINUTES') {
                sh './check-remote-service.sh'
            }
        }
    }
}
```

`retry(3)` allows up to three attempts total, and a manual abort is not retried. Here, the timeout limits each attempt; put `timeout` outside `retry` to set one limit for the whole retry sequence. Replace the sample script with a repeatable check from your project. Retrying a deployment or another non-idempotent action might repeat side effects.

## Sources

- [Jenkins: Pipeline steps — `retry`](https://www.jenkins.io/doc/pipeline/steps/workflow-basic-steps/#retry-retry-the-body-up-to-n-times) — checked 15 Dec 2026.
- [Pipeline: Basic Steps plugin](https://plugins.jenkins.io/workflow-basic-steps/) — public release 1129.v60e3c7e6654d; requires Jenkins 2.568.3 for that release; availability checked 15 Dec 2026.
- [Pipeline: Nodes and Processes plugin](https://plugins.jenkins.io/workflow-durable-task-step/) — public release 1479.v56e587f413a_7; requires Jenkins 2.479.3 for that release; availability checked 15 Dec 2026.
