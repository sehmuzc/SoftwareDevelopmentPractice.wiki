The Git commands that we have to be familiar with are the ones below. 
* Init, Clone
* Diff, Log, Status
* Add, Commit
* Checkout
* Branch, Merge
* Push, Pull

* Init, Clone

The git init command creates a new Git repository.  It can be used to convert an existing, unversioned project to a Git repository or initialize a new, empty repository.  Most other Git commands are not available outside of an initialized repository, so this is usually the first command we should run in a new project.

# Init
Init command creates a Git Directory. This is how the directory looks like. [Git Directory](https://github.com/sehmuzc/Boun1/blob/main/images/GitDirectory.png)
git init
This command turns a directory into an empty Git repository. This is the first step in creating a repository. After running git init, adding and committing is possible.

`$ git init`

# Add and Commit 
These two commands are used to get stuff done.

`$ git add <file or directory name>`

`$ git commit -m "Commit message in quotes"`

# Branch

Create a new branch `$ git branch <branch_name>`

List all remote or local branches` $ git branch -a`

Delete a branch `$ git branch -d <branch_name>`

# Checkout
**Checkout** switches which label "commit" will advance. Moves HEAD to that label. Updates the working directory.

ID represents content+author+date+log+previous commit. It is a checksum and every ID is unique. Every commit is unique, commits never change.
Staging ares may be known as Index or Cache.

git checkout master switches to the branch master.

# Merge
Integrate branches together. git merge combines the changes from one branch to another branch.

Merge changes into current branch `$ git merge <branch_name>`

## Working with others
Push,Fetch,Pull are used to work with others.

The git push command is used to upload local repository content to a remote repository.

The git pull command is used to fetch and download content from a remote repository and immediately update the local repository to match that content
Pull = Fetch + Merge.

git fetch is a primary command used to download contents from a remote repository. git fetch is used in conjunction with git remote , git branch , git checkout , and git reset to update a local repository to the state of a remote.
`git fetch <options> <remote name> <branch name>`

# Clone
Clones a repository into a newly created directory, creates remote-tracking branches for each branch in the cloned repository (visible using git branch --remotes), and creates and checks out an initial branch that is forked from the cloned repository’s currently active branch.
`git clone [--template=<template-directory>]`

# Status
git status, git branch or git branch -r gives the current branch information to us.
`$ git status`

## Important Notes

Rebase should not be done after push command, it would be dangerous.


