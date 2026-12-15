# 8 - Jenkins: `load` a workspace script or use a Shared Library?

They both bring Groovy into a Pipeline, but they fetch it from different places.

- `load 'scripts/helper.groovy'` evaluates a file at a path relative to the current directory (`pwd()`), usually inside the workspace.
- A Shared Library is configured in Jenkins and can be reused by multiple Pipelines from its own source repository.

Use `load` for a small script that belongs to this workspace. Use a Shared Library when the helper has a life beyond one checkout and needs a shared version.

```groovy
// scripts/helper.groovy
def greet() {
    echo 'Hello from the workspace script'
}
return this
```

Then the Jenkinsfile can load and call it:

In a Pipeline from SCM or multibranch job, check out the repository before loading the file:

```groovy
node {
    checkout scm
    def helper = load 'scripts/helper.groovy'
    helper.greet()
}
```

## Sources

- [Jenkins Pipeline: Groovy steps](https://www.jenkins.io/doc/pipeline/steps/workflow-cps/) — `load` reads a workspace file; checked 15 Dec 2026.
- [Jenkins: Extending with Shared Libraries](https://www.jenkins.io/doc/book/pipeline/shared-libraries/) — Shared Library configuration and SCM; checked 15 Dec 2026.
- [Pipeline: Groovy plugin](https://plugins.jenkins.io/workflow-cps/) — public plugin; release 4407.v05c0cb_8fb_827 requires Jenkins 2.568.3 for that release; checked 15 Dec 2026.
