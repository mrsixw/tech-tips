# 20 - Jenkins: use `post` for the tidy-up

Put notifications or cleanup in Declarative Pipeline’s `post` block, where they run after the main work. `always` is a good home for an action that should happen whatever the result:

```groovy
// Inside the top-level pipeline block:
post {
    always {
        echo 'Build finished; archive reports or send a status update here.'
    }
    cleanup {
        echo 'Cleanup runs after the other post conditions.'
    }
}
```

Other useful conditions include `success`, `failure`, `unstable`, and `aborted`. `cleanup` runs after the other post-condition blocks, making it a neat last stop for tidy-up.

If the Pipeline uses top-level `agent none`, workspace steps such as `sh` or `archiveArtifacts` need an agent-provisioned stage instead.

## Sources

- [Jenkins: Pipeline syntax — post](https://www.jenkins.io/doc/book/pipeline/syntax/#post) — checked 15 Dec 2026.
- [Pipeline: Declarative plugin](https://plugins.jenkins.io/pipeline-model-definition/) — public release 2.2296.vdf475b_647b_d8; requires Jenkins 2.504.3 for that release; availability checked 15 Dec 2026.
