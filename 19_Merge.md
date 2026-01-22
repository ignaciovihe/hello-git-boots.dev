# Git – Merge

## Purpose of Branches

* Branches allow you to make changes safely without affecting the main branch.
* Once changes are ready, you merge them back into the main branch to include them in the final product.

---

## Visual Representation

Before merge:

```
A - B - C    main
   \
    D - E    other_branch
```

After merging `other_branch` into `main`:

```
A - B - C - F    main
   \     /
    D - E        other_branch
```

* `F` is a **merge commit** that has **C and E as parents**, combining the changes from both branches.

---

## Assignment Steps

1. Switch back to `main`:

```bash
git switch main
```

2. Update `contents.md` with:

```
# contents

- titles.md: The movie titles in the WebFlyx collection
- classics.csv: A comma-separated list of classic movies
- quotes: A directory of files containing memorable quotes from movies
```

3. Commit the changes:

```bash
git add contents.md
git commit -m "E: update contents.md"
```

Your commit history should now look like:

```
A - B - C - E    main
         \
           D     add_classics
```

4. Visualize your commit history with ASCII art:

```bash
git log --oneline --graph --all
```

Optional:

```bash
git log --graph docs
git log --all docs
```

5. Run and submit the CLI tests.
