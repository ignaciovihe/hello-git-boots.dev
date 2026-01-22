# Git – Rebase

## Rebase vs Merge

* Rebase is often debated among developers.
* Many issues arise from **misunderstanding rebase**, not Git itself.
* Purpose: keep a clean, linear history without extra merge commits.

## Visualizing Rebase

Current commit history:

```
A - B - C    main
   \
    D - E    feature_branch
```

### Problem

* Working on `feature_branch` while `main` has new commits.
* Merging `main` into `feature_branch` would create an additional merge commit.

### Solution – Rebase

* Rebase **replays the commits** from `feature_branch` on top of `main`, avoiding a merge commit.
* After rebase:

```
A - B - C         main
         \
          D - E   feature_branch
```
----

# Git Rebase Summary

Purpose:
Use `git rebase` to bring changes from the `main` branch onto your current branch.

Example:
Assume you are on a branch called `jdsl`:

git rebase main

What Happens:
1. Git identifies the latest commit from `main` and uses it as a temporary new base.
2. Each commit from `jdsl` is replayed one at a time onto this new base.
3. The `jdsl` branch is updated to point to the last replayed commit, making it the new permanent branch.

Important Notes:
- The `main` branch is not affected.
- After the rebase, `jdsl` includes all changes from `main`.

