# 9 - Jenkins Shared Libraries: pin the version you build with

Shared Libraries can load from a branch, tag, or commit reference understood by their source control system. Put the reference after `@`:

```groovy
@Library('build-tools@v1') _
```

For Git, a tag is easy to read; a commit ID points to an exact revision. A branch is convenient while developing, but its contents can move.

Pick the reference that matches your goal: a steady release for repeatable builds, or a moving branch when you’re deliberately testing the latest work.

## Sources

- [Jenkins: Extending with Shared Libraries](https://www.jenkins.io/doc/book/pipeline/shared-libraries/) — supported SCM version references; checked 15 Dec 2026.
- [Pipeline: Groovy Libraries plugin](https://plugins.jenkins.io/pipeline-groovy-lib/) — public plugin; release 822.vc95f70dea_db_7 requires Jenkins 2.555.1 for that release; checked 15 Dec 2026.
