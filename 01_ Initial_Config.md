# Git Quick Config

Git needs your information to track who makes code changes. To ensure proper credit (or blame), set your **name** and **email**.

## Git Configuration Levels

* **Global**: applies to all repositories (most common)
* **Repository**: applies only to a specific project

## Check Current Config

```bash
git config get user.name
git config get user.email
```

## Set Your Identity (Global)

```bash
git config set --global user.name "github_username_here"
git config set --global user.email "email@example.com"
```

## Set Default Branch

```bash
git config set --global init.defaultBranch master
```

* Using `master` for now (Git default). Later, can switch to `main` (GitHub default).

## Verify Configuration

* Your global configuration is stored in `~/.gitconfig`:

```bash
cat ~/.gitconfig
```

* Should show your `user.name`, `user.email`, and `init.defaultBranch` settings.
