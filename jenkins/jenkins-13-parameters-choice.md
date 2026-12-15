# 13 - Jenkins: offer a tidy choice with Pipeline parameters

Need a user to pick a target before the run starts? Put a `choice` parameter in Declarative Pipeline:

```groovy
pipeline {
    agent any
    parameters {
        choice(name: 'TARGET', choices: ['test', 'preview'], description: 'Where to run?')
    }
    stages {
        stage('Show choice') {
            steps { echo "Target: ${params.TARGET}" }
        }
    }
}
```

Jenkins offers the listed values in **Build with Parameters**, then exposes the selected value through `params`. Keep the choices small and meaningful; a menu of two good options beats a text box full of typos.

## Sources

- [Jenkins: Pipeline syntax — parameters](https://www.jenkins.io/doc/book/pipeline/syntax/#parameters) — checked 15 Dec 2026.
- [Pipeline: Declarative plugin](https://plugins.jenkins.io/pipeline-model-definition/) — public release 2.2296.vdf475b_647b_d8; requires Jenkins 2.504.3 for that release; availability checked 15 Dec 2026.
