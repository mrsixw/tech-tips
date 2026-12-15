# 34 - Jenkins: bind a credential only where you need it

Keep secrets in Jenkins Credentials, then scope their use to a small block with the Credentials Binding plugin:

```groovy
withCredentials([string(credentialsId: 'demo-token', variable: 'TOKEN')]) {
    sh 'tool --token "$TOKEN"'
}
```

The single-quoted Groovy string lets the shell expand `$TOKEN`; it avoids interpolating the secret into the Pipeline command itself. Jenkins masks many secret values in logs, but masking is a safety net, not permission to print or expose them. Keep the binding block short and don’t run untrusted code while the credential is in scope.

## Sources

- [Credentials Binding plugin](https://plugins.jenkins.io/credentials-binding/) — public release 728.v902a_273b_8947; requires Jenkins 2.479.3; checked 15 Dec 2026.
- [Pipeline: Basic Steps reference — `withCredentials`](https://www.jenkins.io/doc/pipeline/steps/credentials-binding/) — checked 15 Dec 2026.
- [Jenkins LTS changelog](https://www.jenkins.io/changelog-stable/) — public LTS 2.580.3, released 25 Nov 2026; availability checked 15 Dec 2026.
