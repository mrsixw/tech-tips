# 35 - Jenkins: skip the automatic checkout when you don’t need it

By default, an agent-backed Declarative Pipeline loaded from SCM (for example, a multibranch Pipeline) checks out source code. For a job that only calls an external service or runs a pre-installed tool, skip that checkout:

```groovy
options {
    skipDefaultCheckout()
}
```

If a later stage does need that repository, check it out there with `checkout scm`. This keeps setup focused and avoids fetching code into stages that never use it.

## Sources

- [Jenkins Pipeline syntax — `skipDefaultCheckout`](https://www.jenkins.io/doc/book/pipeline/syntax/) — checked 15 Dec 2026.
- [Jenkins LTS changelog](https://www.jenkins.io/changelog-stable/) — public LTS 2.580.3, released 25 Nov 2026; availability checked 15 Dec 2026.
