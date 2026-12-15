# Git: Stash new files too

Need to switch tasks, but your new file is still untracked? Plain `git stash` leaves untracked files behind. Add `-u` to bring them along:

```sh
git stash push -u -m "wip: sample config"
```

Later, restore that stash with:

```sh
git stash pop
```

`-u` includes untracked files; ignored files stay out. Stashes are local scratch space, not a backup system, so commit or back up anything you cannot afford to lose.

**Sources:** [Git stash](https://git-scm.com/docs/git-stash), [Git 2.56.1 release](https://github.com/git/git/releases/tag/v2.56.1). Availability checked 15 December 2026; Git 2.56.1.
