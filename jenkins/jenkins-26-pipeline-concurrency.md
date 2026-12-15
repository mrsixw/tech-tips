# 26 - Jenkins: decide what a new build does to the old one

Two builds of the same Pipeline can overlap unless you tell Jenkins what to do:

```groovy
options {
    disableConcurrentBuilds(abortPrevious: true)
}
```

With `abortPrevious: true`, a newer run stops the earlier one. Leave the argument out to queue instead. Aborting suits “check the latest change” jobs; it can be the wrong choice for a deployment or any job that must finish its work.

## Sources

- [Jenkins Pipeline syntax — `disableConcurrentBuilds`](https://www.jenkins.io/doc/book/pipeline/syntax/#options) — checked 15 Dec 2026.
- [Jenkins LTS changelog](https://www.jenkins.io/changelog-stable/) — public LTS 2.580.3, released 25 Nov 2026; availability checked 15 Dec 2026.
