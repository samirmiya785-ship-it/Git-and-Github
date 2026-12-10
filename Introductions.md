Hey there Freshy Developers, I am Sammer and I am here to make your git journey easier. Here we will discuss about everything from basics to advanced terms related to git and github. So let's get started..


# How to install git on your device: 
    We donot need any external applications to install git on our device. We simply can use command line or you can visit official website and download the installer for your operating system. Git is available for Windows, macOS, and Linux and is available at https://git-scm.com/downloads.


# Introduction to basic git terms:

Gits: Basically Git can be understood as a software or a version control system (VCS) that tracks the files that you have previously changed. It is used to manage the history of your code and also collaborate with others for developing in different repositories.


Repository: Repository is simply a collection of files and folders that are used to store your files and derectories together. To create a git repository you can simply go to github and create a repository or,
you can run:
```bash
git status
git init
```
git status command will show you the current state of your repository. git init command will create a new folder on your system and initialize it as a git repository. This adds a hidden .git folder to your project.


Git Commit: Before pushing your code to github first you have to give a message or a snapshot that you have changed in your file so that your change can be recorded. This message is known as Git commit. Commit simply means to save your changes permanently. To commit your code you have to run:
```bash
git commit -m "<your commit message>"
``` 
the -m is used to add message to the commit,
 missing -m can lead to error.
For a standard commit file you can write your commmit message like you are giving a order to someone.
for example: I just changed the theme of my website, the commit message can be written as:
git commit -m "Change the theme of my website".
Atomic commits are a way to make sure that each commit is a self-contained unit of work. This means that if one commit fails, you can always go back to a previous commit and fix the issue. This is important for maintaining a clean and organized history in your repository.


Git Stage: Stage is a way to tell git to track a particular file or folder. You can use the following command to stage a file:
```bash
git init
git add <file> <file2>
git status
```


Git logs: Git logs are the method to see the history of your repository. For this run:
```bash
git log
to see only the commit messages run:
git log --oneline
```

Gitignore: Gitignore is a file that tells git which files and folders to ignore. It is a way to prevent git from tracking certain files or folders. You can create a gitignore file and add list of files and folders to ignore by running:
create a .gitignore file
Then write the file names you want git to ignore like <.env>

