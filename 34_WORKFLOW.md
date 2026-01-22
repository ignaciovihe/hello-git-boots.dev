# My Workflow

While on the topic of pull requests, here is a note on a simple Git workflow. 90% of the time, you will only need a handful of Git commands to get your work done.

# Keep Stuff on GitHub

Keep all serious projects on GitHub. This provides a backup in case your computer fails, and allows you to clone the repo on another machine to continue working.

# Rebase vs. Merge

Configure Git to rebase by default on pull, rather than merge, to maintain a linear history. You can set this globally with:

git config set --global pull.rebase true

# My Solo Workflow

When working alone, usually stick to a single branch, main. Git is mostly used to keep a remote backup and a history of changes. Rarely use separate branches.

Typical solo workflow:

1. Make changes to files.
2. Stage changes: git add . (or git add <files> for specific files)
3. Commit changes: git commit -m "a message describing the changes"
4. Push to remote: git push origin main

Optional tools like git log or git reset are occasionally useful, but the above commands cover the core solo workflow.

# My Team Workflow

When working in a team, Git usage expands. Here’s a typical workflow:

1. Update local main branch: git pull origin main
2. Create a new branch for changes: git switch -c <branchname>
3. Make changes to files
4. Stage changes: git add .
5. Commit changes: git commit -m "a message describing the changes"
6. Push changes to the new branch: git push origin <branchname> (not main)
7. Open a pull request on GitHub to merge changes into main
8. Request team review of the pull request
9. Once approved, merge changes into main on GitHub
10. Delete the feature branch and repeat the process for the next set of changes


