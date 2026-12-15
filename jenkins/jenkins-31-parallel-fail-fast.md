# 31 - Jenkins: stop sibling stages when parallel work fails

Parallel checks save time, but a known failure can leave the other branches burning agent minutes. Add `failFast true` to their parent stage:

```groovy
stage('Checks') {
    failFast true
    parallel {
        stage('Unit') {
            steps { sh './unit-tests.sh' }
        }
        stage('Lint') {
            steps { sh './lint.sh' }
        }
    }
}
```

When one branch fails, Jenkins aborts its sibling branches and the parallel stage fails. Use it when the remaining work no longer adds useful feedback; leave it off when you want every check result from the run.

## Sources

- [Jenkins Pipeline syntax — Parallel](https://www.jenkins.io/doc/book/pipeline/syntax/) — checked 15 Dec 2026.
- [Jenkins LTS changelog](https://www.jenkins.io/changelog-stable/) — public LTS 2.580.3, released 25 Nov 2026; availability checked 15 Dec 2026.
