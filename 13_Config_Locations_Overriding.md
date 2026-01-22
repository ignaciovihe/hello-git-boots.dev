# Git Config – Locations

Git configuration can exist in several places, from most general to most specific:

* **system**: `/etc/gitconfig` — applies to all users on the system
* **global**: `~/.gitconfig` — applies to all repositories of the current user
* **local**: `.git/config` — applies only to the current repository
* **worktree**: `.git/config.worktree` — applies to part of a repository

### Typical usage

* ~90% of the time: use **`--global`** (e.g., for `user.name` and `user.email`)
* ~9% of the time: use **`--local`** for project-specific settings
* ~1% of the time: touch **system** or **worktree** configs (rare)

## Overriding rules

If the same key is set in multiple locations, the **most specific one wins**.

Example:

* If `user.name` is set in `~/.gitconfig` (global)
* And also set in `.git/config` (local)
  → Git will use the **local** value for that repository.
