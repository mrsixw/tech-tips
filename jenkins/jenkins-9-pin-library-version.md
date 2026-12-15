# 9 - Jenkins Shared Libraries: pin the version you build with

Shared Libraries can load from a branch, tag, or commit reference understood by their source control system. Put the reference after `@`:

```groovy
@Library('build-tools@0123456789abcdef0123456789abcdef01234567') _
```

For Git, a full commit SHA selects an exact revision when the configured SCM retrieval method can resolve it. A branch or tag is a named reference and can move, even if teams often treat release tags as stable.

If you specify a version that differs from a configured default, the library must allow version overrides; see [tip 10](jenkins-10-default-library-version.md).

Pick the reference that matches your goal: use a full commit SHA when you need an exact revision, or a branch when you’re deliberately testing moving work.

## Sources

- [Jenkins: Extending with Shared Libraries](https://www.jenkins.io/doc/book/pipeline/shared-libraries/) — supported SCM version references; checked 15 Dec 2026.
- [Pipeline: Groovy Libraries plugin](https://plugins.jenkins.io/pipeline-groovy-lib/) — public plugin; release 822.vc95f70dea_db_7 requires Jenkins 2.555.1 for that release; checked 15 Dec 2026.
