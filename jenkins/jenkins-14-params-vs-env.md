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

Here `RUN_CHECKS` stays a Boolean when read from `params`. Parameter values are also exported as environment variables when the build starts. Use `env.BUILD_NUMBER` in Groovy or `$BUILD_NUMBER` inside a shell. That distinction saves you from treating the string `'false'` as a Groovy truthy value.

## Sources

- [Jenkins: Using a Jenkinsfile — handling parameters and environment variables](https://www.jenkins.io/doc/book/pipeline/jenkinsfile/#handling-parameters) — checked 15 Dec 2026.
- [Pipeline: Declarative plugin](https://plugins.jenkins.io/pipeline-model-definition/) — public release 2.2296.vdf475b_647b_d8; requires Jenkins 2.504.3 for that release; availability checked 15 Dec 2026.
