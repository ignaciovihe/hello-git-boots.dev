# Patterns

It would be rough if `.gitignore` files only accepted exact filepath section names. Luckily, they don't! Let's go over some of the most common patterns.

# Wildcards

The `*` character matches any number of characters except for a slash (`/`). For example, to ignore all `.txt` files:

*.txt

This ignores files like `/princess_diaries.txt` and `/contacts/your_mom.txt` since they're both `.txt` files.

# Rooted Patterns

Patterns starting with a `/` are anchored to the directory containing the `.gitignore` file. For example:

/main.py

This ignores `/main.py` in the root directory, but not `/src/main.py` in a subdirectory.

# Negation

You can negate a pattern by prefixing it with an exclamation mark (`!`). For example:

*.txt
!/important.txt

This ignores all `.txt` files except `/important.txt`. Note that `/self_affirmations/important.txt` would still be ignored.

# Comments

Lines starting with `#` are comments. For example:

# Ignore all .txt files
*.txt

Comments help explain unconventional or complex rules, especially in team projects.

# Order Matters

The order of patterns in a `.gitignore` file determines their effect. Patterns can override each other. For example:

temp/*
!temp/instructions.md

Everything in the `temp/` directory would be ignored **except** `instructions.md`. If the order were reversed, `instructions.md` would be ignored.

You can read more about available patterns in the official Git documentation.

# Assignment

Use this `.gitignore` file (located at the project root) to answer the question:

# *.js

*.txt
!names.txt

/src/main.py

content.md


