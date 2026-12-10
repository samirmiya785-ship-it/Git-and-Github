# GitHub: A Beginner's Guide

GitHub is an online service for hosting Git repositories. Git tracks a project's changes; GitHub stores repositories online and adds tools for collaboration, code review, project discussions, and automation.

## 1. Create a GitHub account

1. Visit [github.com](https://github.com/) and choose **Sign up**.
2. Enter an email address, create a password, and choose a username.
3. Complete the verification steps and confirm your email address.
4. In your account settings, enable two-factor authentication (2FA) to help protect your account.

Your username is part of your public profile and repository addresses, so choose one you are comfortable sharing. Never share your password or authentication codes.

## 2. Understand repositories

A repository (or **repo**) is a project's files and folders together with their Git history. A repository on GitHub is a **remote** copy that you can access online. Your local repository is the copy on your computer.

Repositories can be:

- **Public**: anyone can view the repository.
- **Private**: only you and people you grant access can view it.

Visibility does not make secrets safe: never commit passwords, API keys, access tokens, private keys, or personal information. If a secret is committed, removing it from the latest version may not remove it from the history; revoke or rotate the exposed secret.

## 3. Create a repository on GitHub

1. Sign in and select **New repository** (often available from the **+** menu).
2. Enter a repository name and, optionally, a description.
3. Choose **Public** or **Private**.
4. For a new project, you can add a README, select a `.gitignore` template, and choose a license.
5. Select **Create repository**.

The README describes the project and is commonly displayed on the repository's main page. A `.gitignore` lists files Git should not track, such as generated files or local configuration. A license explains how others may use and distribute your work; choose one that fits your project.

If you already have a project on your computer, you can either create an empty GitHub repository and connect it to your local repository, or clone a new GitHub repository and add your files to it. Avoid initializing both copies with separate files if you are not sure how to combine their histories.

## 4. Clone a repository to your computer

On the repository page, select **Code** and copy its HTTPS or SSH URL. Then run:

```bash
git clone <repository-url>
cd <repository-name>
```

Cloning downloads the repository and its history and sets up a remote, usually named `origin`. You need to authenticate with GitHub to push changes to repositories where you have write access. Use GitHub's supported sign-in flow, a credential manager, or SSH; do not put a password or token directly into a command or source file.

## 5. Save and upload your changes

GitHub does not automatically receive edits from your computer. Git stages and commits changes locally; pushing sends committed changes to GitHub:

```bash
git status
git add <file>
git commit -m "Describe your change"
git push
```

Use `git add .` only when you have checked `git status` and intend to stage all listed changes. To download updates from GitHub, use `git pull`. See [Pull.md](./Pull.md) and [Push.md](./Push.md) for more details.

## 6. Work with branches and pull requests

A **branch** lets you work on changes separately from the main line of development. A common workflow is:

```bash
git switch main
git pull
git switch -c <new-branch-name>
```

Make and commit your changes, then publish the branch:

```bash
git push -u origin <new-branch-name>
```

On GitHub, open a **pull request (PR)** to propose merging your branch into another branch. A PR lets people review changes, discuss them, and run checks before merging. A Git pull (`git pull`) is a local Git command; a pull request is a GitHub collaboration feature.

## 7. Other useful GitHub features

- **Issues**: report bugs, suggest features, and track work.
- **Forks**: create your own GitHub copy of someone else's repository, often to contribute changes.
- **Code review**: discuss proposed changes on a pull request before they are merged.
- **Releases**: publish named versions of a project, sometimes with downloadable files and release notes.
- **GitHub Actions**: automate tasks such as running tests when changes are pushed.
- **GitHub Pages**: host certain websites directly from a repository.

You may not have permission to change every repository you can see. For projects you do not own, follow their contribution instructions and use a fork and pull request if required.

## 8. Good habits

- Write a useful README explaining what the project does and how to use it.
- Make small, clear commits and use descriptive commit messages.
- Check `git status` before staging or committing.
- Keep secrets and sensitive data out of repositories, including private ones.
- Use a license when you want to specify how others may use your work.
- Turn on 2FA and review repository access permissions.
- Read a project's contribution guide and code of conduct before contributing.
