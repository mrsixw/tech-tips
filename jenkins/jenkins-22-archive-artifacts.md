# 22 - Jenkins: archive the files future-you will ask for

Need a build output after the Pipeline run ends? Archive it:

```groovy
// A stage inside the Pipeline's stages block:
stage('Package') {
    steps { archiveArtifacts artifacts: 'dist/*.zip', fingerprint: true }
}
```

Jenkins keeps archived files with the build, and `fingerprint: true` records where that artifact came from. Use `stash` for a handoff between stages in one run; use `archiveArtifacts` when the file should be available from the completed build.

Choose a narrow pattern so the build page stays a useful shelf, not a garage sale.

## Sources

- [Jenkins: Recording tests and artifacts](https://www.jenkins.io/doc/pipeline/tour/tests-and-artifacts/) — archiving and fingerprinting; checked 15 Dec 2026.
- [Pipeline: Basic Steps plugin](https://plugins.jenkins.io/workflow-basic-steps/) — public release 1129.v60e3c7e6654d; requires Jenkins 2.568.3 for that release; availability checked 15 Dec 2026.
