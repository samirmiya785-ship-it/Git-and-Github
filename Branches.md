## Branches in GIT ## 
Branches are just simply a method to work for different semi projects of a same project at the same time.They allow you to create a separate line of development that can be worked on independently of the main branch. Some developers can work on Header, some can work on Footer, some can work on Content, and some can work on Layout. This is a good example of how branches can be used in git. This allows to make changes to a project without affecting the main branch or when you want to work on a new feature or bug fix.

## Creating a new branch ##
To create a new branch you can simply run: 
```bash
 git checkout main
 git pull origin main
 git checkout -b <new-branch-name>
 git push -u origin <new-branch-name>
```
## HEAD in GIT ##
HEAD is simply a pointer that points to the latest commit of the current branch you are working on. When we create a new branch it is automatically set as the HEAD branch.

## Some terms for git branching ##
git branch - This command lists all the branches in the current repository.
git branch bug-fix - This command creates a new branch called bug-fix.
git switch bug-fix - This command switches to the bug-fix branch.
git log - This command shows the commit history for the current branch.
git switch main - This command switches to the main branch.
git switch -c dark-mode - This command creates a new branch called dark-mode. the -c flag is used to create a new branch.
git checkout orange-mode - This command switches to the orange-mode branch.

# Note: Commit before switching to a branch Go to .git folder and checkout to the HEAD file

## Merge Git Branches ##
After finishing the work on a certain branch it is necessary to merge the branches so that everything gets connected. There are  two types of git merges .i.e Fast-Forward merge and 3-way merge
# fast forward merge:
When you are done working on a branch, you can merge it back into the main branch. For this run:
 git checkout main
 git merge <branch-name>

# 3-way merge:
Here git looks at 3 different commits [common ancestor of branches + tips of each branch] and combines the changes into one merge commit. When you are done working on a branch, you can merge it back into the main branch. You can do it by running: 
```bash
 git checkout main
 git pull origin main
 git merge bug-fix
 git push origin main
```
## Some commands for Branches in GIT ##
 Rename a branch:
 ```bash
git branch -m <old-branch-name> <new-branch-name>

 Delete a Branch: 
git branch -d <branch-name>

 Checkout a branch:
git checkout <branch-name>

 List all branch:
git branch
```