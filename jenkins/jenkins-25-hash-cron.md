# 25 - Jenkins: use `H` to spread scheduled builds around

If every job starts at midnight, your agents get a midnight traffic jam. Jenkins’ cron syntax has `H` (“hash”) to spread jobs across a time slot:

```groovy
triggers {
    cron('H H(2-4) * * 1-5')
}
```

This schedules the job once on weekdays during the 2–4 a.m. window, at a stable, job-specific time. `H` is not a random new time on every run; it helps distribute a fleet of jobs without losing a predictable schedule.

## Sources

- [Jenkins Pipeline syntax — cron](https://www.jenkins.io/doc/book/pipeline/syntax/#jenkins-cron-syntax) — checked 15 Dec 2026.
- [Jenkins LTS changelog](https://www.jenkins.io/changelog-stable/) — public LTS 2.580.3, released 25 Nov 2026; availability checked 15 Dec 2026.
