# Git Commit

After staging a file, you can **commit** it.

* A **commit** is a snapshot of the repository at a given point in time.
* Commits save the state of the repo and track changes to the project.
* Each commit has a **message** describing the changes.

## Commit Staged Files

```bash
git commit -m "your message here"
```

## Example for WebFlyx

Commit `contents.md` with a message:

```bash
git commit -m "A: add contents.md"
```

* After committing, run:

```bash
git status
```

* The file should no longer be staged.

## Tip: Amend Commit Message

If you need to change the last commit message:

```bash
git commit --amend -m "A: add contents.md"
```
