# 29 - Jenkins: put a timer on a human approval

An approval step can pause a Pipeline while someone is away. Give the stage a timeout so it doesn’t wait forever:

```groovy
stage('Promote') {
    options {
        timeout(time: 15, unit: 'MINUTES')
    }
    input {
        message 'Promote this build?'
    }
    steps {
        echo 'Approved; carry on.'
    }
}
```

If nobody responds within 15 minutes, Jenkins aborts the stage. Pick a window that fits the real approval process, and remember that timeout includes the time spent waiting for an agent.

## Sources

- [Jenkins Pipeline syntax — `input` and stage options](https://www.jenkins.io/doc/book/pipeline/syntax/#input) — checked 15 Dec 2026.
- [Jenkins LTS changelog](https://www.jenkins.io/changelog-stable/) — public LTS 2.580.3, released 25 Nov 2026; availability checked 15 Dec 2026.
