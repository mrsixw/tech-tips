# 21 - Jenkins: `stash` it here, `unstash` it later

Need to pass a small file between agents or workspaces in the same Pipeline run? Stash it on the build agent, then unstash it where it’s needed:

```groovy
pipeline {
    agent none
    stages {
        stage('Build') {
            agent { label 'linux-builder' }
            steps {
                sh 'mkdir -p dist && printf "Hello\\n" > dist/index.html'
                stash name: 'site', includes: 'dist/**'
            }
        }
        stage('Test') {
            agent { label 'linux-test' }
            steps {
                unstash 'site'
                sh 'test -f dist/index.html'
            }
        }
    }
}
```

Stashes are scoped to that Pipeline run and are normally discarded when it finishes. Use them for handoffs, not long-term storage. For large files or lots of data, consider an external artifact store instead.

## Sources

- [Jenkins: Pipeline steps — `stash` and `unstash`](https://www.jenkins.io/doc/pipeline/steps/workflow-basic-steps/#stash-stash-some-files-to-be-used-later-in-the-build) — checked 15 Dec 2026.
- [Pipeline: Basic Steps plugin](https://plugins.jenkins.io/workflow-basic-steps/) — public release 1129.v60e3c7e6654d; requires Jenkins 2.568.3 for that release; availability checked 15 Dec 2026.
