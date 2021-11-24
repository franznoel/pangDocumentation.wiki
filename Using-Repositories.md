# Using Repositories

Two of the repositories I use are Google Code and Github. Google Code will be deprecated, which previously used SVN and Mercurial, but I'll try to explain how to use only SVN and Git, focusing on command lines (only for the simple ones that I normally use).

## Using SVN
* **svnadmin create** - initializes an SVN repository.
* **svn checkout _repository_** - (instead of creating) this will checkout the indicated repository from an existing remote SVN server.
* **svn add _file array_** - records the files or folders as an addition to the next commit.
* **svn rm _file array_** - records files or folders as a removal to the next commit.
* **svn commit -m "Message"** - commits the file to the repository with a given message.

## Using Git
* **git init** - initializes a Git repository (if you're creating a repository)
* **git clone _repository_** - Clones the target repository to your local (if you have an existing repository)
* **git checkout _branch_** - checkout the branch inside the local server.
* **git add _file array_** - records the files or folders as addition to the next commit, which will be saved locally.
* **git add _file array_** - records the files or folders as a removal to the next commit, which will be saved locally.
* **git commit -m "Message"** - commits the file to the repository with a given message.
* **git branch _branchname_** - creates a new branch.
* **git branch -d _branchname_** - deletes the branch name.
* **git merge _branchname_** - merges the branch to the current branch.
* **git rebase HEAD~2** - from the current branch, it will merge all commits depending on the number specified in HEAD~n.
* **git commit --amend --no-edit** - Include the staged files into the previous commit
* **git stash --include-track** - stash all files including new files.w
* **git rebase <branch>** - Change the base of the current branch
* **git rebase -i HEAD~<number>** - Interactive change for rewording a comment, adding more files into a commit, dropping a commit.
* **git fetch origin <remote_branch>:<target_local_branch>** - Remote branch
