# Git – Switching Branches

## Using `git switch`

The recommended way to switch branches is:

```bash
git switch branch_name
```

Example:

```bash
git switch prime
```

* This switches your working directory to the branch `prime`.

---

## Older Method: `git checkout`

The old command also works:

```bash
git checkout prime
```

* `checkout` can also switch branches, but it has more responsibilities (restoring files, checking out commits).
* `git switch` is simpler and more intuitive for branch switching.

---

## Assignment

1. Switch to `main`:

```bash
git switch main
```

2. Verify:

```bash
git branch
```

* The branch you are on will have an asterisk `*` next to it.

3. Switch back to `add_classics`:

```bash
git switch add_classics
```

4. Verify again with:

```bash
git branch
```

5. Run and submit CLI tests.
