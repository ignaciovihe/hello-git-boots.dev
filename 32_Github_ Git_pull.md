# Pull

Fetching is useful, but most of the time we want the actual file changes from a remote repo, not just the metadata.

# Command Syntax

git pull [<remote>/<branch>]

The bracketed remote and branch are optional. If you run git pull without specifying them, Git pulls the current branch from its configured remote.

# Assignment

Use the GitHub UI to commit a change to the remote repo, then pull that change into the local repo.

Steps:

1. Navigate to your GitHub repo in your browser.
2. Ensure the GitHub repo's main branch latest commit is G.
3. Open the classics.csv file on the main branch.
4. Click the pencil icon in the top-right corner to edit the file.
5. Add a new line at the end of the file:
   Willow, Ron Howard, 1988
6. Commit the change using the GitHub UI with the commit message:
   J: update classics.csv
   (No extended description needed.)

Local repository steps:

7. In your local repo, make sure you are on the main branch.
8. Run the following command to ensure pulls use merge instead of rebase:
   git config set pull.rebase false
9. Merge the update_dune branch into main so main includes commits A through I.
10. Run:
    git pull origin main
    This should create a merge commit.
11. Rename the merge commit message to start with:
    K:
12. Verify everything worked:
    git log --oneline
    You should see commits A through K locally.
13. Delete the update_dune branch locally.

