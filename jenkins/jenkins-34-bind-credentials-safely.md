# 34 - Jenkins: bind a credential only where you need it

Keep secrets in Jenkins Credentials, then scope their use to a small block with the Credentials Binding plugin:

```groovy
withCredentials([string(credentialsId: 'demo-token', variable: 'TOKEN')]) {
    sh '''
        set +x
        ./publish.sh
    '''
}
```

Here, `publish.sh` reads `TOKEN` from its environment. The single-quoted Groovy string avoids interpolating the secret into the Pipeline command, and `set +x` disables shell tracing. Don’t put secrets in command-line arguments, print them, or run untrusted code while they’re in scope. Other processes running as the same account on an agent may be able to read environment variables.

## Sources

- [Credentials Binding plugin](https://plugins.jenkins.io/credentials-binding/) — public release 728.v902a_273b_8947; requires Jenkins 2.479.3; checked 15 Dec 2026.
- [Credentials Binding step reference — `withCredentials`](https://www.jenkins.io/doc/pipeline/steps/credentials-binding/) — checked 15 Dec 2026.
- [Jenkins LTS changelog](https://www.jenkins.io/changelog-stable/) — public LTS 2.580.3, released 25 Nov 2026; availability checked 15 Dec 2026.
