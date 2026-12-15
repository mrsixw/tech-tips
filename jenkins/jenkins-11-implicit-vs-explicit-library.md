# 11 - Jenkins Shared Libraries: implicit or explicit?

Jenkins offers two ways to make a configured Shared Library available to Pipelines:

- **Implicit:** Jenkins loads it automatically, so the Jenkinsfile can use its globals without an annotation.
- **Explicit:** The Jenkinsfile opts in with `@Library('build-tools@v1') _`.

Implicit loading is convenient for a library every job should use. Explicit loading makes dependencies visible at the top of each Jenkinsfile, and lets it choose a version when configuration permits.

Pick the setting that makes the dependency easiest for the next person to spot.

## Sources

- [Jenkins: Extending with Shared Libraries](https://www.jenkins.io/doc/book/pipeline/shared-libraries/) — implicit loading and `@Library`; checked 15 Dec 2026.
- [Pipeline: Groovy Libraries plugin](https://plugins.jenkins.io/pipeline-groovy-lib/) — public plugin; release 822.vc95f70dea_db_7 requires Jenkins 2.555.1 for that release; checked 15 Dec 2026.
