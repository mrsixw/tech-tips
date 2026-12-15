# 14 - Jenkins: use `params` for choices, `env` for the shell

Pipeline parameters are available in Groovy through `params`; environment variables are available through `env`. Shell steps see parameter values as environment variables too, but parameter values are not all strings in Groovy.

```groovy
pipeline {
    agent any
    parameters {
        booleanParam(name: 'RUN_CHECKS', defaultValue: true, description: 'Run checks?')
    }
    stages {
        stage('Check') {
            steps {
                script {
                    if (params.RUN_CHECKS) {
                        echo "Checking build ${env.BUILD_NUMBER}"
                    }
                }
            }
        }
    }
}
```

Here `params.RUN_CHECKS` is a Boolean; `env.RUN_CHECKS` is the string `'true'` or `'false'`. In Groovy, even the string `'false'` is truthy, so `if (env.RUN_CHECKS)` won’t do what you mean. Compare it explicitly with `'true'`, or use `params.RUN_CHECKS` for the Boolean.

## Sources

- [Jenkins: Using a Jenkinsfile — handling parameters and environment variables](https://www.jenkins.io/doc/book/pipeline/jenkinsfile/#handling-parameters) — checked 15 Dec 2026.
- [Pipeline: Declarative plugin](https://plugins.jenkins.io/pipeline-model-definition/) — public release 2.2296.vdf475b_647b_d8; requires Jenkins 2.504.3 for that release; availability checked 15 Dec 2026.
