# Merge Pull Request

In a typical team workflow, you would ask a teammate to review your pull request. If they approve of the changes, they would approve the pull request, and you’d be clear to merge.

In our case, since we control the repo, there’s no need to wait for approval.

# Assignment

1. Merge the pull request on GitHub to bring the remote add_classics branch into the remote main branch. You should see that it added 4 commits.
2. Delete the remote add_classics branch (GitHub will prompt you to do so after the merge is successful).
3. Switch back to your main branch locally.
4. Run git pull origin main to bring the changes from the remote main branch to your local main branch. You should see a fast-forward merge.
5. Delete the local add_classics branch: git branch -d add_classics


