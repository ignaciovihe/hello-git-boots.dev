# Git Config

Git stores author information so that it can track who made changes in each commit.

## Example (do not run yet)

```bash
git config set --global user.name "ThePrimeagen"
git config set --global user.email "the.primeagen@aol.com"
```

### Breakdown of the command

* **git config**: command to interact with Git configuration
* **set**: add or update a value
* **--global**: stores config in `~/.gitconfig` (use `--local` for repo-only config)
* **user**: section
* **name / email**: key within the section
* **"ThePrimeagen" / email**: value being set

> Note: this course requires Git **2.46.0 or later**. Older Git versions used flags like `--get`, `--set`, and `--list` (still work, but may warn).

## Assignment – Local config for WebFlyx

Set these keys **locally** (no `--global` flag):

```bash
git config set webflyx.ceo "ThePrimeagen"
git config set webflyx.cto "TheLaneagen"
git config set webflyx.valuation "mid"
```

## View your local config

```bash
git config list --local
```

Or inspect the file directly:

```bash
cat .git/config
```
