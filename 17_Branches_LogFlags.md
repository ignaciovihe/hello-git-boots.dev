# Git – Log Flags

## git log Overview

`git log` shows the history of commits in your repository.

### Useful Flags

1. **--decorate**

* Controls how branch names and refs are displayed.
* Options:

  * `short` (default)
  * `full` (full ref name)
  * `no` (no decoration)

Examples:

```bash
git log --decorate=full   # shows full ref names
git log --decorate=no     # hides branch names
```

> A ref is just a pointer to a commit. All branches are refs, but not all refs are branches.

2. **--oneline**

* Shows a compact view of the commit history.

```bash
git log --oneline
```

* Makes it easier to see the log at a glance.

---

## Assignment

Run git log with **full decoration** and **oneline** together:

```bash
git log --decorate=full --oneline
```
