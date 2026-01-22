# Git Config – Remove Section

Sometimes sections in your Git configuration are unnecessary. For example, the `webflyx` section is not required for Git to function.

## Remove an Entire Section

Use the `remove-section` subcommand to delete a whole section:

```bash
git config remove-section <section>
```

## Assignment

* Remove the entire `webflyx` section from your **local Git configuration**:

```bash
git config remove-section webflyx
```

* Note: Default sections like `core` will remain, which is normal.
