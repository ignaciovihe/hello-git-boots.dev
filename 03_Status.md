# Git Status

Files in a Git repository can be in several states:

* **untracked**: Not being tracked by Git
* **staged**: Marked for inclusion in the next commit
* **committed**: Saved to the repository's history

The `git status` command shows the current state of your repository. It tells you which files are untracked, staged, or committed.

## Create Table of Contents File

In the root of your `webflyx` directory, create a file called `contents.md`:

```bash
echo "# contents" > contents.md
```

* `.md` is a markdown file, commonly used for documentation.

## Check Repository Status

After creating the file, check its status:

```bash
git status
```

* Run CLI tests from wit
