# Making Fetch Happen

Now, to bring the remote webflyx repo's info into our webflyx-local repo, we have to fetch it.

# Command

git fetch

This downloads copies of all the contents of the .git/objects directory (and other bookkeeping information) from the remote repository into your current one.

# Assignment

1. Run git fetch inside the webflyx-local repo.
2. Run find .git/objects to see all the new objects that were fetched!

---

# Not Fetched

Just because we fetched all of the metadata from the remote webflyx repo doesn't mean we have all of the files.

# Assignment

To demonstrate this, run git log inside the webflyx-local repo. You should see that you don't have any commits.




