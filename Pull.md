# Pulling changes from GitHub

`git pull` downloads new commits from a remote repository and integrates them into your current local branch. It is commonly described as a `git fetch` followed by a merge.

## Get the latest changes

First, check which branch you are on and whether you have uncommitted changes:

```bash
git status
```

To update your local `main` branch from the remote named `origin`, run:

```bash
git switch main
git pull origin main
```

Here, `origin` is the remote repository and `main` is the branch to pull from. If your current branch is already connected to its remote branch, you can often run just:

```bash
git pull
```

## If there are merge conflicts

Git may report a conflict when local and remote changes affect the same part of a file. Open each reported file, resolve the conflict, save it, and then stage and commit the resolution:

```bash
git add <file>
git commit
```

A Git pull updates your local branch; it is different from a GitHub pull request, which proposes changes for review and merging on GitHub.
