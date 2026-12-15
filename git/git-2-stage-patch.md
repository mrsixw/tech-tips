# Git: Stage only the hunks you mean

One file can contain both the fix you want and a half-finished thought. `git add -p` lets you choose which changes enter the next commit.

```sh
git add -p src/example.py
```

Git shows a hunk and offers choices. Press `y` to stage it, `n` to skip it, or `s` to split it into smaller hunks. Then inspect the result:

```sh
git diff --cached
```

The index is your draft commit. A quick review now can save a “why is that debug print here?” moment later.

New files do not have hunks yet. Run `git add -N path/to/new-file` first to make one available for patch selection. To stage only part of a new file, press `e` to edit its hunk; `s` cannot split a single whole-file hunk.

**Sources:** [Git add](https://git-scm.com/docs/git-add), [Git 2.56.1 release](https://github.com/git/git/releases/tag/v2.56.1). Availability checked 15 December 2026; Git 2.56.1.
