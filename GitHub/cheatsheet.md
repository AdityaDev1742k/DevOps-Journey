# Git & GitHub — Cheatsheet

```
# Setup
git init
git clone <url>
git config --global user.name "Name"
git config --global user.email "email"

# Status & staging
git status
git add file
git add .
git restore file            # discard unstaged changes

# Committing
git commit -m "message"
git commit --amend          # edit last commit

# Branching
git branch                  # list branches
git branch -M main          # rename current branch
git checkout -b feature/x   # create + switch
git switch feature/x        # switch (modern)
git branch -d name          # delete (safe, merged only)
git branch -D name          # force delete

# Remotes
git remote add origin <url>
git remote -v
git push -u origin main     # push + set tracking
git push origin --delete branch-name
git branch --set-upstream-to=origin/main main

# Syncing
git fetch
git pull
git push

# Merging & rebasing
git merge branch-name
git rebase main
git rebase --continue        # after resolving conflict mid-rebase
git rebase --abort

# Undoing
git reset --soft HEAD~1
git reset --hard HEAD~1
git revert <commit>
git stash
git stash pop

# History
git log --oneline
git log --graph --oneline --all
git diff
git blame file
git reflog

# Tags
git tag v1.0
git tag -a v1.0 -m "release message"
git push origin v1.0
```
