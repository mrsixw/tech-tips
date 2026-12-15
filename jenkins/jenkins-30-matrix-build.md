# 30 - Jenkins: let a matrix multiply your test coverage

Need to test on a few platforms? A Declarative `matrix` expands the combinations into parallel cells:

```groovy
pipeline {
    agent none
    stages {
        stage('Test') {
            matrix {
                agent { label "${PLATFORM}-agent" }
                axes {
                    axis {
                        name 'PLATFORM'
                        values 'linux', 'windows'
                    }
                }
                stages {
                    stage('Run checks') {
                        steps {
                            echo "Testing on ${PLATFORM}"
                        }
                    }
                }
            }
        }
    }
}
```

That’s two cells, one per platform. Create agents with the sample `linux-agent` and `windows-agent` labels, or replace those names with labels already configured in Jenkins. Replace the echo with your checks. Top-level `agent none` avoids keeping another executor idle while the cells run.

## Sources

- [Jenkins Pipeline syntax — Matrix](https://www.jenkins.io/doc/book/pipeline/syntax/) — checked 15 Dec 2026.
- [Pipeline: Declarative plugin](https://plugins.jenkins.io/pipeline-model-definition/) — public release 2.2296.vdf475b_647b_d8; requires Jenkins 2.504.3; checked 15 Dec 2026.
- [Jenkins LTS changelog](https://www.jenkins.io/changelog-stable/) — public LTS 2.580.3, released 25 Nov 2026; availability checked 15 Dec 2026.
