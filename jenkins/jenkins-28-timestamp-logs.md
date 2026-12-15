# 28 - Jenkins: put timestamps on Pipeline log lines

When a log mixes output from several steps, timestamps make the timeline much easier to follow. With the Timestamper plugin installed, enable them for a Declarative Pipeline:

```groovy
options {
    timestamps()
}
```

Now each console line gets a time marker. It’s a small change that turns “what happened first?” into a much less mysterious question.

## Sources

- [Jenkins Pipeline syntax — `timestamps`](https://www.jenkins.io/doc/book/pipeline/syntax/#options) — checked 15 Dec 2026.
- [Timestamper plugin](https://plugins.jenkins.io/timestamper/) — public release 1.32; requires Jenkins 2.555.3; checked 15 Dec 2026.
- [Jenkins LTS changelog](https://www.jenkins.io/changelog-stable/) — public LTS 2.580.3, released 25 Nov 2026; availability checked 15 Dec 2026.
