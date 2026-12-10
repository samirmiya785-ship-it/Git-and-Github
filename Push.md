# Pushing changes to GitHub

`git push` sends your committed local changes to a remote repository, such as a repository hosted on GitHub. It does not send uncommitted changes, so stage and commit your work first.

## Push a branch

Check your changes, stage the file or files you want to send, and commit them:

```bash
git status
git add <file>
git commit -m "Describe your change"
```

For example, to push the `main` branch to the remote named `origin`, run:

```bash
git push origin main
```

When pushing a new branch for the first time, set its upstream branch with:

```bash
git push -u origin <branch-name>
```

After that, you can usually push the branch with:

```bash
git push
```

If Git rejects a push because the remote has commits you do not have locally, pull the remote changes, resolve any conflicts, and then try pushing again.
