# Git: Review the exact next commit

`git diff` shows unstaged edits. To review what will actually go into your next commit, ask for the staged diff:

```sh
git diff --cached
```

Also called `git diff --staged`, this compares the index with `HEAD`. It is a useful last look before `git commit`: staged changes are the parcel, and this is the label check before it leaves the building.

For a compact summary, try:

```sh
git diff --cached --stat
```

**Sources:** [Git diff](https://git-scm.com/docs/git-diff), [Git 2.56.1 release](https://github.com/git/git/releases/tag/v2.56.1). Availability checked 15 December 2026; Git 2.56.1.
