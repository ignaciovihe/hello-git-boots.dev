# Git Essentials

Git is a command-line tool. Required version: **2.46.0 or later** (updates include bug fixes, security patches, new features, and performance improvements).

Check if Git is installed:

```bash
git --version
```

- ✅ Version ≥ 2.46.0 → ready to use  
- ❌ Version < 2.46.0 → install/update Git

Install / update Git on Ubuntu 22.04 / 24.04 (Linux / WSL):

```bash
sudo apt update
sudo apt install software-properties-common  # enables add-apt-repository
sudo add-apt-repository ppa:git-core/ppa
sudo apt update
sudo apt install git
```

Verify installation:

```bash
git --version
```

You should now have Git 2.46.0 or later installed ✅