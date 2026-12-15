# 12 - Jenkins Shared Libraries: test a GitHub library PR in a consumer

Want to see a Shared Library change run in a real Pipeline before merging it? Jenkins documents a GitHub-specific way to point a consumer at the library PR’s head revision.

```groovy
@Library('build-tools@pull/123/head') _
```

Use the PR number for your library change. This works when the library is hosted on GitHub and the consumer’s SCM configuration uses GitHub. It exercises the library from a separate consumer Pipeline, which is a useful integration check.

The number above is just an example—swap in the PR you’re testing.

## Sources

- [Jenkins: Testing library pull request changes](https://www.jenkins.io/doc/book/pipeline/shared-libraries/#testing-library-pull-request-changes) — GitHub and SCM conditions; checked 15 Dec 2026.
- [Pipeline: Groovy Libraries plugin](https://plugins.jenkins.io/pipeline-groovy-lib/) — public plugin; release 822.vc95f70dea_db_7 requires Jenkins 2.555.1 for that release; checked 15 Dec 2026.
