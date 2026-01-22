# Git – Files, Branch Heads, and Using `find` + `cat`

## Git Stores Data in Files

* Git stores all repository information in the `.git` directory at the root of your project.
* Branch tips (heads) are stored in:
  `.git/refs/heads/`
* Each file inside corresponds to a branch and contains the **commit hash** that the branch points to.

Example: `main` branch:
`.git/refs/heads/main`

* Contains something like:

```
5ba786fcc93e8092831c01e71444b9baa2228a4f
```

* This is the commit hash of the tip of `main`.

---

## Assignment

Use `find` and `cat` to see the commit hash of the `main` branch:

```bash
# Find the file for the main branch
find .git/refs/heads -name main

# Display its contents (the commit hash)
cat $(find .git/refs/heads -name main)
```

> Make sure your quotes and parentheses are balanced to avoid the `>` continuation prompt.

---

## Quick Reminder – `cat $(...)`

* `$(...)` is **command substitution**: it runs the command inside and replaces it with its output.
* In this example:

```bash
$(find .git/refs/heads -name main)
```

gets replaced by the path to the `main` branch file.

* `cat $(...)` then **prints the content of that file**, showing the commit hash.
