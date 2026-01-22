# What to Ignore

We've talked about how to ignore files, but the deeper question is what should you ignore? Here are some rules of thumb for coding projects:

- Ignore things that can be generated (e.g., compiled code, minified files, etc.)
- Ignore dependencies (e.g., node_modules, venv, packages, etc.)
- Ignore things that are personal or specific to how you like to work (e.g., editor settings)
- Ignore things that are sensitive or dangerous (e.g., .env files, passwords, API keys, etc.)

# Part Deux

We've covered a lot of Git basics so far. There's certainly more to learn, but now you have a solid foundation to work with as a developer. For more advanced topics, see Part 2 of Learn Git.

# Assignment

Let's ignore a generated file. Generated files can easily be regenerated from the files we do track. In this case, we'll use Pandoc to generate HTML from a Markdown file. We'll ignore the HTML file, but commit the Markdown file.

1. Install Pandoc, a command line tool for converting document formats:

- On Mac: `brew install pandoc`
- On Ubuntu/WSL: `sudo apt install pandoc`

2. Verify installation:

pandoc --version

3. Create a new file at the root of the repository called `advert.md` with the following content:

# WebFlyx: The Future of Content

You thought you knew what the web was capable of. You were _wrong_. WebFlyx is taking the world of online entertainment to an entirely new level. Grab a copy of it at your local electronics store today!

**Available on Floppy Disk!**

_While supplies last._

4. Generate an HTML document from the Markdown file:

pandoc advert.md -o advert.html

5. Optionally, open the HTML in your browser:

- WSL: `explorer.exe advert.html`
- Mac: `open advert.html`
- Linux: `xdg-open advert.html`

6. Add `advert.html` to the `.gitignore` file.

7. Commit your changes with a message starting with `N:`.

8. Run and submit the CLI tests from the root of the project.

# Tip

If you accidentally staged or committed `advert.html`, adding it to `.gitignore` won't remove it from the repository. Remove it manually first:

git rm --cached advert.html

After this, it will continue to be ignored going forward.

