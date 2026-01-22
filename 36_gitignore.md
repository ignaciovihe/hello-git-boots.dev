# Gitignore

As you've seen, it's common to use the following workflow from the top level of your repo:

git add .
git commit -m "some message here"
git push origin main

A problem arises when we want to put files in our project's directory, but we don't want to track them with Git. A `.gitignore` file solves this. For example:
- If you work with Python, ignore `.pyc` and `__pycache__`
- If you are building a server, ignore `.env` files that might hold private keys
- If you work with JavaScript, ignore the `node_modules` directory

Example contents of a `.gitignore` file at the root of a repo:

node_modules
.env

This ignores every path containing `node_modules` as a directory or file name, such as:
- `node_modules/code.js`
- `src/node_modules/code.js`
- `src/node_modules`

It does **not** ignore:
- `src/node_modules_2/code.js`
- `env/node_modules_3`
- `src/node_modules.js`

It also ignores the `.env` file to prevent committing sensitive environment variables (API keys, DB credentials, etc.).

# Assignment

1. Create `secure/passwords.txt` and the `secure` directory if it doesn't exist. Paste the following into the file and save it:

root: 12345
admin: 54321
lane: 00000
prime: APICJJY$$PO!NJ@L

2. Create a file called `guilty_pleasures.md` in the repo's root directory and paste the following into it:

# Guilty Pleasures (tell no one)

- The Notebook
- The Love Guru
- Birdemic: Shock and Terror
- Troll 2
- Manos: The Hands of Fate
- Sharknado

3. Create a `.gitignore` file at the root of the repo and ensure both of those files are ignored. Ignore the entire `secure` directory, not just `passwords.txt`.

touch .gitignore

4. A `.gitignore` is just a plain text file named `.gitignore`. Edit it like any `.txt` or `.md` file.

5. Commit your changes with a message starting with `M:`. Make sure the `.gitignore` file is included in the commit, but **do not commit** `secure/passwords.txt`, the `secure` directory, or `guilty_pleasures.md` (they should stay untracked because they're ignored).


-----

# Nested Gitignore

Your `.gitignore` file does not necessarily need to be at the root of your project.

It's common to have multiple `.gitignore` files in different directories throughout a project. A nested `.gitignore` file only applies to the directory it's in and its subdirectories.

Example project structure:

src/
├── assets/
│   ├── .gitignore
│   ├── cover_art.jpg
│   └── onlydevs.png
├── main.py
├── tests.py
├── venv/
│   └── bin/
│       ├── activate
│       └── python
.gitignore

Contents of `src/assets/.gitignore`:

onlydevs.png
main.py

Contents of the root `.gitignore`:

venv/bin/activate

Explanation:
- The `.gitignore` in `src/assets/` will ignore `onlydevs.png` and `main.py` **inside `src/assets/` and its subdirectories**, but not files outside of it.
- The root `.gitignore` will ignore the `venv/bin/activate` file relative to the root of the repo.
- Nested `.gitignore` files allow fine-grained control over which files are ignored in specific parts of a project.




