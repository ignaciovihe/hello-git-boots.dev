# WebFlyx Git Setup

In this course, we'll manage content for **WebFlyx**, an imaginary self-hosted video streaming application. WebFlyx serves content directly from a Git repository.

## Create Project Directory

Navigate to where you want to store your project, then create and enter a new directory:

```bash
mkdir webflyx
cd webflyx
```

## Initialize Git Repository

Inside the `webflyx` directory, create a new Git repository:

```bash
git init
```

* A hidden `.git` directory is now created, meaning the repository is successfully initialized.
* Confirm by listing all files including hidden ones:

```bash
ls -a
```

* You should see `.git` in the output.

## Next Step

* Run CLI tests from the root of the `webflyx` directory.
