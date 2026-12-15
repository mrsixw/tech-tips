# Git: Make the commit history readable

When branches cross and merge, a plain commit list can look like a queue at the coffee machine. Add a graph:

```sh
git log --oneline --graph --decorate --all
```

`--oneline` keeps each commit compact, `--graph` draws branch lines, `--decorate` shows branch and tag names, and `--all` includes commits reachable from refs available locally, including remote-tracking branches and tags. Drop `--all` if you only want the current branch's history.

It is a quick way to see where a branch split, where it merged, and which commit your branch currently points to.

**Sources:** [Git log](https://git-scm.com/docs/git-log), [Git 2.56.1 release](https://github.com/git/git/releases/tag/v2.56.1). Availability checked 15 December 2026; Git 2.56.1.
