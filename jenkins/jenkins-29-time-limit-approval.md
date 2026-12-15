# 29 - Jenkins: time-limit a human approval without holding an agent

An approval step can pause a Pipeline while someone is away. Put it in a short, agent-free stage with a timeout:

```groovy
pipeline {
    agent none
    stages {
        stage('Approve') {
            options { timeout(time: 15, unit: 'MINUTES') }
            input { message 'Promote this build?' }
            steps { echo 'Approval received.' }
        }
        stage('Promote') {
            agent any
            options { timeout(time: 45, unit: 'MINUTES') }
            steps { echo 'Run the promotion here.' }
        }
    }
}
```

The 15-minute timer covers the approval stage. If nobody responds in time, that stage times out and the later promotion stage does not run. With top-level `agent none`, the human wait doesn’t occupy an executor; the later promotion stage gets its own agent and timeout. Choose windows that fit your process.

## Sources

- [Jenkins Pipeline syntax — `input` and stage options](https://www.jenkins.io/doc/book/pipeline/syntax/) — checked 15 Dec 2026.
- [Jenkins LTS changelog](https://www.jenkins.io/changelog-stable/) — public LTS 2.580.3, released 25 Nov 2026; availability checked 15 Dec 2026.
