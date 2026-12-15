# 22 - Jenkins: archive the files future-you will ask for

Need a build output after the Pipeline run ends? Archive it:

```groovy
// A stage inside the Pipeline's stages block:
stage('Package') {
    steps { archiveArtifacts artifacts: 'dist/*.zip', fingerprint: true }
}
```

Jenkins keeps archived files with the build, and `fingerprint: true` records where that artifact came from. Use `stash` for a handoff between agents or workspaces in one run; use `archiveArtifacts` when the file should be available from the completed build.

Choose a narrow pattern so the build page stays a useful shelf, not a garage sale.

## Sources

- [Jenkins: Recording tests and artifacts](https://www.jenkins.io/doc/pipeline/tour/tests-and-artifacts/) — archiving and fingerprinting; checked 15 Dec 2026.
- [Jenkins Pipeline Steps Reference — `archiveArtifacts`](https://www.jenkins.io/doc/pipeline/steps/core/#archiveartifacts-archive-the-artifacts) — built into Jenkins core; Jenkins LTS 2.580.3 was available on 15 Dec 2026.
- [Jenkins LTS changelog](https://www.jenkins.io/changelog-stable/) — public LTS 2.580.3, released 25 Nov 2026; checked 15 Dec 2026.
