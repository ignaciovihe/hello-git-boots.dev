# What Is a Branch?

A Git **branch** allows you to track different sets of changes separately.

For example, if you are working on a large web project and want to experiment with a new color scheme, you can create a new branch called `color_scheme` instead of modifying the main project directly (currently the `master` branch).

When you're done:

* If you like the changes, you can **merge** the `color_scheme` branch back into `master`.
* If you don’t like the changes, you can simply delete the `color_scheme` branch and keep `master` unchanged.

## Under the Hood

A branch is simply a **named pointer to a specific commit**.

When you create a new branch, you are not copying the entire project — you are just creating a new pointer that refers to an existing commit. The commit that a branch points to is called the **tip of the branch**.

Because branches are just pointers, they are lightweight and inexpensive to create. Creating 10 branches does **not** create 10 copies of your project on your disk.

## Assignment (command to remember)

To check which branch you are currently on (make sure you are inside the `webflyx` directory):

```bash
git branch
```

You should see that you are on `master`, since we set `init.defaultBranch` to `master` earlier in the course.

---

# Default Branch

So far, we have been using Git’s default branch: **master**.

GitHub has changed its default branch to **main**, so it is generally recommended to use `main` as your default branch if you work primarily with GitHub.

## How to rename a branch

```bash
git branch -m oldname newname
```

## Set `main` as the default branch globally

```bash
git config --global init.defaultBranch main
```

> Git config keys are case-insensitive: `defaultBranch` and `defaultbranch` are equivalent (Git just displays them in lowercase).

## Important: this only affects new repos

After changing this setting, **existing repositories will still use `master`**.

### To update your current repo (WebFlyx)

1. Check your current branch:

   ```bash
   git branch
   ```

   (You will still be on `master`.)

2. Rename `master` to `main`:

   ```bash
   git branch -m master main
   ```

3. Verify:

   ```bash
   git branch
   ```

   (You should now be on `main`.)
