# 10 - Jenkins Shared Libraries: know what a default version buys you

Jenkins can configure a default version for a Shared Library. If a Pipeline names the library without a version, Jenkins uses that default.

```groovy
@Library('build-tools') _
```

No default configured? Then specify one, such as `@Library('build-tools@v1') _`. If the library configuration blocks version overrides, a Pipeline cannot choose a different reference itself.

This setting keeps Jenkinsfiles shorter, but make sure everyone knows which version the short form resolves to.

## Sources

- [Jenkins: Extending with Shared Libraries](https://www.jenkins.io/doc/book/pipeline/shared-libraries/) — defaults and override setting; checked 15 Dec 2026.
- [Pipeline: Groovy Libraries plugin](https://plugins.jenkins.io/pipeline-groovy-lib/) — public plugin; release 822.vc95f70dea_db_7 requires Jenkins 2.555.1 for that release; checked 15 Dec 2026.
