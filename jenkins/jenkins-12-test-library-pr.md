# 12 - Jenkins Shared Libraries: test a GitHub library PR in a consumer

Want to check a Shared Library change in a consumer Pipeline? Jenkins documents a GitHub-specific way to retrieve a library PR’s head revision:

```groovy
@Library('build-tools-pr-test@0123456789abcdef0123456789abcdef01234567') _
```

Replace the example with the reviewed commit SHA from your library PR. The handbook also shows `pull/123/head`, but that ref moves when new commits are pushed, so it may run code that was not reviewed. GitHub PR refs work when the library’s configured SCM retrieval uses GitHub and supports pull request references. Configure a dedicated test library for this purpose, with version overrides enabled there if needed; do not enable overrides on a production trusted library just to try a PR.

An untrusted library is still running with its consumer job’s credentials and agent permissions. Test unreviewed or fork changes only in a disposable job with no credentials, no deploy or push rights, and isolated agents. A trusted global library can run outside the Groovy sandbox with Jenkins privileges; only load a reviewed commit into one. Folder-level libraries are always untrusted, but that alone does not isolate the job.

This checks the library from a separate consumer Pipeline, which is a useful integration step.

The SHA above is just an example—swap in the reviewed commit from the PR you’re testing.

## Sources

- [Jenkins: Testing library pull request changes](https://www.jenkins.io/doc/book/pipeline/shared-libraries/#testing-library-pull-request-changes) — GitHub and SCM conditions; checked 15 Dec 2026.
- [Pipeline: Groovy Libraries plugin](https://plugins.jenkins.io/pipeline-groovy-lib/) — public plugin; release 822.vc95f70dea_db_7 requires Jenkins 2.555.1 for that release; checked 15 Dec 2026.
