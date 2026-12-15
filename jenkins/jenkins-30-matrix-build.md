# 30 - Jenkins: let a matrix multiply your test coverage

Need to test a few platform and runtime combinations? A Declarative `matrix` expands the combinations into parallel cells:

```groovy
pipeline {
    agent none
    stages {
        stage('Test') {
            matrix {
                agent { label "${PLATFORM}-agent" }
                tools { jdk "jdk-${JDK}" }
                axes {
                    axis {
                        name 'JDK'
                        values '21', '25'
                    }
                    axis {
                        name 'PLATFORM'
                        values 'linux', 'windows'
                    }
                }
                stages {
                    stage('Run checks') {
                        steps {
                            echo "Testing JDK ${JDK} on ${PLATFORM}"
                        }
                    }
                }
            }
        }
    }
}
```

That’s four cells: two JDKs times two platforms. Each cell selects a configured tool named `jdk-21` or `jdk-25` and requests a `linux-agent` or `windows-agent`. Replace the echo with your checks; top-level `agent none` avoids keeping another executor idle while the cells run.

## Sources

- [Jenkins Pipeline syntax — Matrix](https://www.jenkins.io/doc/book/pipeline/syntax/) — checked 15 Dec 2026.
- [Pipeline: Declarative plugin](https://plugins.jenkins.io/pipeline-model-definition/) — public release 2.2296.vdf475b_647b_d8; requires Jenkins 2.504.3; checked 15 Dec 2026.
- [Oracle: JDK 21 GA](https://blogs.oracle.com/java/the-arrival-of-java-21) and [JDK 25 GA](https://blogs.oracle.com/java/the-arrival-of-java-25) — public toolchain versions used in the example; checked 15 Dec 2026.
- [Jenkins LTS changelog](https://www.jenkins.io/changelog-stable/) — public LTS 2.580.3, released 25 Nov 2026; availability checked 15 Dec 2026.
