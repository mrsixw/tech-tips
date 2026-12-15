# 27 - Jenkins: keep a useful number of build records

Build history is handy, but keeping every run forever turns storage into a junk drawer. A Pipeline can set its own retention policy:

```groovy
options {
    buildDiscarder(logRotator(numToKeepStr: '20'))
}
```

This targets the most recent 20 build records and, by default, their associated logs and artifacts. Keep-forever builds or separate artifact-retention settings can leave more than 20 records or artifacts behind. Adjust the number to fit how often the job runs and how long its output is useful.

## Sources

- [Jenkins Pipeline syntax — `buildDiscarder`](https://www.jenkins.io/doc/book/pipeline/syntax/) — checked 15 Dec 2026.
- [Jenkins LTS changelog](https://www.jenkins.io/changelog-stable/) — public LTS 2.580.3, released 25 Nov 2026; availability checked 15 Dec 2026.
