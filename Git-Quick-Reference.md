### Official Documentation

https://git-scm.com/

### Tutorials and Reference

https://www.atlassian.com/git/tutorials/

https://git-scm.com/book/en/v2

### Basic Installation

https://git-scm.com/downloads

or

install Atlassian SourceTree Git GUI

https://www.atlassian.com/software/sourcetree/overview

### Learn the command line

https://www.codecademy.com/learn/learn-the-command-line

---

## Basic Usage

### Create a repo

`git init`

### Clone an existing repo

`git clone [repoURL]`

### Basic Backup

Stage all changed/new files for commit...

`git add .`

Then commit...

`git commit -m "[Helpful Commit Message]"`

And lastly push to remote...

`git push`

### Create a branch

`git checkout -b new_branch`

### Retrieve changes that someone else has made.

This could be you on another computer (e.g. home and work) or a teammate.

Pull changes from remote

`git pull`

or, to pull a specific branch

`git pull origin [branch]`