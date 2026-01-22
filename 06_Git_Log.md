# Git Log

A Git repository is a list of commits, where each commit represents the full state of the repository at a given point in time.

## Viewing Commit History

* Use `git log` to see the history of commits.
* You can see:

  * Who made a commit
  * When the commit was made
  * What was changed
  * The commit hash (unique identifier)

## Commit Hash

* Each commit has a unique identifier called a **commit hash**, e.g.:

```
5ba786fcc93e8092831c01e71444b9baa2228a4f
```

* You can refer to a commit using the **first 7 characters**, e.g., `5ba786f`.

## Commands

### Standard Log

```bash
git log
```

* Starts an interactive pager. Scroll with arrow keys, exit with `q`.

### Limited Log Without Pager

```bash
git --no-pager log -n 10
```

* Shows up to 10 commits, without using the interactive pager.
