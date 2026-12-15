# 30 - Jenkins: let a matrix multiply your test coverage

Need to test a few platform and runtime combinations? A Declarative `matrix` expands the combinations into parallel cells:

```groovy
stage('Test') {
    matrix {
        agent { label "${OS}" }
        axes {
            axis {
                name 'JDK'
                values '21', '25'
            }
            axis {
                name 'OS'
                values 'linux', 'windows'
            }
        }
        stages {
            stage('Run checks') {
                steps {
                    echo "Testing JDK ${JDK} on ${OS}"
                }
            }
        }
    }
}
```

That’s four cells: two JDKs times two operating systems. Each cell requests the agent label named by its `OS` value, so configure those agents and JDK tools in Jenkins.

## Sources

- [Jenkins Pipeline syntax — Matrix](https://www.jenkins.io/doc/book/pipeline/syntax/) — checked 15 Dec 2026.
- [Pipeline: Declarative plugin](https://plugins.jenkins.io/pipeline-model-definition/) — public release 2.2296.vdf475b_647b_d8; requires Jenkins 2.504.3; checked 15 Dec 2026.
- [Jenkins LTS changelog](https://www.jenkins.io/changelog-stable/) — public LTS 2.580.3, released 25 Nov 2026; availability checked 15 Dec 2026.
