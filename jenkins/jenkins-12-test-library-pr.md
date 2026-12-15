# 12 - Jenkins Shared Libraries: test a GitHub library PR in a consumer

Want to check a Shared Library change in a consumer Pipeline? Jenkins documents a GitHub-specific PR ref that loads the current head:

```groovy
@Library('build-tools-pr-test@pull/123/head') _
```

Swap in your PR number. The ref moves when new commits are pushed, so it always follows the latest PR head and may run code that has not been reviewed. This works when the library’s configured SCM retrieval uses GitHub and supports pull request references.

For a reviewed commit, prefer its full SHA only when the configured SCM retrieval can fetch that PR commit and resolve SHA versions—for example, through a PR refspec or a branch in the library repository. A dedicated PR-test library must be untrusted; scope it to a disposable test folder or use a Global Untrusted library. Never enable version overrides for PR testing on a Global Trusted library.

An untrusted library still runs with its consumer job’s credentials and agent permissions. Test unreviewed or fork changes only in a disposable job with no accessible credentials (controller-level credentials are available to all jobs), no deploy or push rights, and isolated agents. A trusted global library can run outside the Groovy sandbox with Jenkins privileges. Folder-level libraries are always untrusted, but that alone does not isolate the job.

This checks the library from a separate consumer Pipeline, which is a useful integration step.

The SHA above is just an example—swap in the reviewed commit from the PR you’re testing.

## Sources

- [Jenkins: Testing library pull request changes](https://www.jenkins.io/doc/book/pipeline/shared-libraries/#testing-library-pull-request-changes) — GitHub and SCM conditions; checked 15 Dec 2026.
- [Jenkins: Credentials](https://www.jenkins.io/doc/book/security/credentials/) — controller and folder credential availability; checked 15 Dec 2026.
- [Pipeline: Groovy Libraries plugin](https://plugins.jenkins.io/pipeline-groovy-lib/) — public plugin; release 822.vc95f70dea_db_7 requires Jenkins 2.555.1 for that release; checked 15 Dec 2026.
