# 15 - Jenkins: keep environment variables in their lane

Put values needed by every stage in the top-level `environment` block. Put a one-stage setting inside that stage, where it can’t wander off and surprise a later step.

```groovy
pipeline {
    agent any
    environment { APP_NAME = 'sample-app' }
    stages {
        stage('Test') {
            environment { TEST_MODE = 'quick' }
            steps { sh 'echo "$APP_NAME ($TEST_MODE)"' }
        }
    }
}
```

The top-level value applies throughout the Pipeline; the stage value applies only to steps in that stage. For temporary changes within steps, `withEnv` works in both Declarative and Scripted Pipeline.

## Sources

- [Jenkins: Using a Jenkinsfile — setting environment variables](https://www.jenkins.io/doc/book/pipeline/jenkinsfile/#setting-environment-variables) — checked 15 Dec 2026.
- [Pipeline: Declarative plugin](https://plugins.jenkins.io/pipeline-model-definition/) — public release 2.2296.vdf475b_647b_d8; requires Jenkins 2.504.3 for that release; availability checked 15 Dec 2026.
