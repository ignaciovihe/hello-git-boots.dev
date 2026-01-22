# Git Trees and Blobs

Git uses plumbing objects to store everything internally. Two key objects are:

* **tree**: Git's way of storing a directory.
* **blob**: Git's way of storing a file.

## Inspecting a Commit

Example using `git cat-file -p` on a commit:

```bash
> git cat-file -p 5ba786fcc93e8092831c01e71444b9baa2228a4f

tree 4e507fdc6d9044ccd8a4a3061324c9f711c4667d
author ThePrimeagen <the.primeagen@aol.com> 1705891256 -0700
committer ThePrimeagen <the.primeagen@aol.com> 1705891256 -0700

A: add contents.md
```

### What We Can See From the Commit

* The **tree object**
* The **author**
* The **committer**
* The **commit message**

> We cannot see the contents of `contents.md` directly because the **blob object stores the file content**.

## Assignment / Steps

1. Use `git cat-file -p` with the **tree object's hash** to see the blobs it contains:

```bash
git cat-file -p 4e507fdc6d9044ccd8a4a3061324c9f711c4667d
```

2. Identify the **blob object hash** for `contents.md`.
3. Use `git cat-file -p` on the blob hash to view the file's contents:

```bash
git cat-file -p <blob-hash>
```

4. For CLI tests, redirect the output to a temporary file:

```bash
git cat-file -p <blob-hash> > /tmp/blobfile.txt
```
