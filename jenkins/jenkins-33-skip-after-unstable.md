# 33 - Jenkins: stop later stages after an unstable result

If a stage marks the build `UNSTABLE`, later stages may no longer be useful. The Declarative option `skipStagesAfterUnstable()` tells Jenkins to skip them:

```groovy
options {
    skipStagesAfterUnstable()
}
```

For example, put test report collection in the test stage’s `post` section, then this option can skip a later publish stage. The Pipeline still finishes with its unstable result, so the warning stays visible.

## Sources

- [Jenkins Pipeline syntax — `skipStagesAfterUnstable`](https://www.jenkins.io/doc/book/pipeline/syntax/#options) — checked 15 Dec 2026.
- [Pipeline: Declarative plugin](https://plugins.jenkins.io/pipeline-model-definition/) — public release 2.2296.vdf475b_647b_d8; requires Jenkins 2.504.3; checked 15 Dec 2026.
- [Jenkins LTS changelog](https://www.jenkins.io/changelog-stable/) — public LTS 2.580.3, released 25 Nov 2026; availability checked 15 Dec 2026.
