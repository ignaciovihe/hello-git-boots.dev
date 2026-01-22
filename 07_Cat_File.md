# Git Cat-File

Git has a built-in plumbing command, `cat-file`, which allows you to **see the contents of a commit** without dealing directly with object files.

## View Commit Contents

```bash
git cat-file -p <hash>
```

* `-p` = pretty-print the commit content for readability.

## Example Workflow

1. Get the hash of your last commit:

```bash
git log -1
```

2. View the commit content:

```bash
git cat-file -p <last-commit-hash>
```

3. For CLI tests, redirect output to a file:

```bash
git cat-file -p <last-commit-hash> > /tmp/catfileout.txt
```

* Run and submit CLI tests from within your repository.
