# Git – Merge Commits

## What is a Merge Commit

* A **merge commit** is the result of merging two branches together.

### Example Visual

Before merge:

```
A - B - C    main
   \
    D - E    vimchadsonly
```

Merge `vimchadsonly` into `main`:

```bash
git switch main
git merge vimchadsonly
```

**Steps Git performs:**

1. Finds the **merge base** (best common ancestor). In this case: A
2. Replays changes from `main` starting from the merge base into a new commit
3. Replays changes from `vimchadsonly` starting from the merge base onto `main`
4. Records the result as a new commit (F)
5. F has **two parents**, C and E

After merge:

```
A - B - C - F    main
   \     /
    D - E        vimchadsonly
```

---

## Assignment

1. Current history:

```
A - B - C - E    main
         \
           D     add_classics
```

2. Merge `add_classics` into `main`:

```bash
git switch main
git merge add_classics
```

* Update the commit message to start with `F:` (e.g., `F: Merge branch 'add_classics'`)
* Save and close the editor

3. Visualize the merge commit:

```bash
git log --oneline --graph --parents
```

4. Run and submit CLI tests while still on `main`.

---

## Tips – Editing Commit Messages

### If you mess up:

```bash
git commit --amend -m "F: Merge branch 'add_classics'"
```

### How to save and exit editor

* **Nano:** Ctrl + X → Y → Enter
* **Vim:** Esc → : → wq → Enter
* **VSCode:** Ctrl + S / Cmd + S → Close the window
