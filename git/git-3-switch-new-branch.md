# Git: Start a branch in one hop

`git switch -c` creates a branch and moves you onto it in one command. No branch-switching gymnastics required.

```sh
git switch -c fix/quiet-logs
```

The new branch starts from your current commit. Pick a name that hints at the work, and you can get back to the previous branch with `git switch -`.

```sh
git switch -
```

That dash is Git shorthand for “the branch I was just on.” Handy when your terminal has too many tabs and your brain has too few.

**Sources:** [Git switch](https://git-scm.com/docs/git-switch), [Git 2.56.1 release](https://github.com/git/git/releases/tag/v2.56.1). Availability checked 15 December 2026; Git 2.56.1.
