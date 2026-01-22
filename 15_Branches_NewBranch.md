# Git – New Branch

## Current Branch

You should already be on your **default branch** (`main`).

Check which branch you are on:

```bash
git branch
```

---

## Two Ways to Create a Branch

1. **Create a branch without switching:**

```bash
git branch my_new_branch
```

* Creates a new branch `my_new_branch` but **does not switch** to it.

2. **Create a branch and switch immediately (recommended):**

```bash
git switch -c my_new_branch
```

* `switch` = change branch
* `-c` = create if it doesn’t exist
* Your new branch starts from your **current commit**.

### Example

If `main` has commits A → B → C, then:

```bash
git switch -c my_new_branch
```

* `my_new_branch` will start at commit C, same as `main`.

---

## Assignment

* Create and switch to a branch called `add_classics`:

```bash
git switch -c add_classics
```

* Verify:

```bash
git branch
```

* Submit CLI tests.

---

## Troubleshooting

* `git switch` requires Git >= 2.23.0.
* If you have an older version, use:

```bash
git checkout -b my_new_branch
```
