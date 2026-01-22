# Git Config – Unset

The `unset` subcommand is used to **remove a configuration value**.

## Syntax

```bash
git config unset <section>.<key>
```

## Assignment

1. Remove the local key `webflyx.cto`:

```bash
git config unset webflyx.cto
```

* Verify that it was removed using:

```bash
git config list --local
```

2. Optional: Remove the entire `webflyx` section:

```bash
git config --remove-section webflyx
```


# Git Config – Duplicates

Unlike typical key/value stores (e.g., Python dictionaries), Git **allows duplicate keys** in its configuration.

## Unset All vs Single

* `git config unset key` → removes **only the first occurrence** of the key.
* `git config unset --all key` → removes **all occurrences** of the key.

```bash
git config unset --all example.key
```

## Assignment – Multiple CEOs

Some projects, like WebFlyx, allow multiple CEOs. Add multiple values to the same key using `--append`:

```bash
git config set --append webflyx.ceo "Warren"
git config set --append webflyx.ceo "Carson"
git config set --append webflyx.ceo "Sarah"
```

* Check your configuration:

```bash
git config list --local
```

* To remove **all CEOs at once**, use:

```bash
git config unset --all webflyx.ceo
```
