# 21 - Jenkins: `stash` it here, `unstash` it later

Need to pass a small file from one stage to another in the same Pipeline run? Stash it, then unstash it where it’s needed:

```groovy
pipeline {
    agent any
    stages {
        stage('Build') {
            steps { stash name: 'site', includes: 'dist/**' }
        }
        stage('Test') {
            steps { unstash 'site' }
        }
    }
}
```

Stashes are scoped to that Pipeline run and are normally discarded when it finishes. Use them for handoffs, not long-term storage. For large files or lots of data, consider an external artifact store instead.

## Sources

- [Jenkins: Pipeline steps — `stash` and `unstash`](https://www.jenkins.io/doc/pipeline/steps/workflow-basic-steps/#stash-stash-some-files-to-be-used-later-in-the-build) — checked 15 Dec 2026.
- [Pipeline: Basic Steps plugin](https://plugins.jenkins.io/workflow-basic-steps/) — public release 1129.v60e3c7e6654d; requires Jenkins 2.568.3 for that release; availability checked 15 Dec 2026.
