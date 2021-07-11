## Basic Basics
* `git clone https://github.com/ucsbdeepspace/sdi_pipeline` make a local copy of the pipeline
* `git pull` (from inside pipeline dir): sync local copy with remote copy
* `git add </path/to/file>` add changes in file to current commit-tracked changes
* `git commit` commit all tracked changes as one "unit" of work
* `git push` sync local commits with remote host
## Branching
* `git branch` list all branches
* `git checkout -b <new name>` make and switch local to a new branch
* `git merge <branch>` merge <branch> into current branch
* `git checkout <branch>` switch local directory to <branch>
* `git push --set-upstream origin norm_sources` Creates your local branch in the remote repository
## Other useful stuff
* `git log` print list of commits with hashes
* `git checkout <hash>` go back in time and switch to a particular hash
* `git status` Check which files have been changed on this branch since the last commit
* `git diff <filename>` look at the changes you've made since the last commit
* `git stash` put your uncommitted/unstaged changes away in a git provided stash so that you can switch to working on something else
You can make pull requests for branches on the github app.
