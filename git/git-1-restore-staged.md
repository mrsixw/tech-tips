# Git: Unstage a file without losing your edits

Staged the wrong file? `git restore --staged` takes it out of the next commit while leaving your working copy alone.

```sh
git restore --staged notes.md
git status --short
```

The file is unstaged, but your edits are still there. Think of the index as a packing list: this removes `notes.md` from the box, not from your desk. From any directory, `git restore --staged :/` unstages every path in the repository. Keep `--staged`: without it, `git restore <file>` overwrites working-tree edits. Check `git status` before committing.

**Sources:** [Git restore](https://git-scm.com/docs/git-restore/), [Git 2.56.1 release](https://github.com/git/git/releases/tag/v2.56.1). Availability checked 15 December 2026; Git 2.56.1.
