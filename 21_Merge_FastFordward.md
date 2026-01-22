# Git – Fast Forward Merge

## What is a Fast Forward Merge

* The simplest type of merge.
* Happens when the branch being merged has **all the commits** of the base branch.
* Git just moves the pointer of the base branch to the tip of the feature branch.

### Visual Example

Before merge:

```
      C     delete_vscode
     /
A - B       main
```

Merge `delete_vscode` into `main`:

```bash
git switch main
git merge delete_vscode
```

After merge (fast-forward):

```
            delete_vscode
A - B - C   main
```

* **No merge commit is created** in a fast-forward merge.

### Common Workflow

1. Create a branch for a new change
2. Make the change
3. Merge the branch back into main
4. Delete the branch
5. Repeat

---

## Assignment Steps

1. Delete the old branch `add_classics`:

```bash
git branch -d add_classics
```

2. Create a new branch off `main`:

```bash
git switch -c update_titles
```

3. Update `titles.md` by adding the movie:

```
The Curious Case of Benjamin Button
```

4. Commit the changes (use `G:` prefix for the message):

```bash
git add titles.md
git commit -m "G: update titles.md with Benjamin Button"
```

5. Verify the commit:

```bash
git log --oneline
```

----

# Git – Fast Forward Commit

## What is a Fast Forward Commit

* A fast-forward commit happens when the branch being merged is ahead of the base branch and contains all its commits.
* Git simply moves the pointer of the base branch to the tip of the feature branch.
* **No merge commit is created**.

### Visual Example

**Before merge:**

```
      C     other_branch
     /
A - B       main
```

**After merge (`git merge other_branch`):**

```
            other_branch
A - B - C   main
```
