# Git & GitHub — Notes

### Git core concepts
- Git is a **distributed** version control system — every clone has the full history, not just the latest snapshot.
- **Working directory** → **staging area (index)** → **local repo (commits)** → **remote repo**.
- A **commit** is an immutable snapshot with a unique hash, a message, an author, a timestamp, and a pointer to its parent commit(s).
- **Branches** are just movable pointers to a commit — lightweight, cheap to create.
- `HEAD` points to whichever commit/branch you currently have checked out.

### The staging area
- `git add` moves changes from working directory → staging area.
- Staging lets you build a commit out of only some of your changes, even if more files are modified.
- `git status` shows staged vs unstaged vs untracked changes at any point.

### Branching & merging
- `git branch` — list/create branches; `git checkout -b name` or `git switch -c name` — create and switch.
- **Fast-forward merge** — when the target branch has no new commits since the branch diverged, git just moves the pointer forward.
- **Three-way merge** — when both branches have diverged, git creates a new merge commit with two parents.
- **Merge conflicts** happen when the same lines were changed differently on both branches — git marks the conflict in the file (`<<<<<<<`, `=======`, `>>>>>>>`) and you resolve manually, then `git add` + `git commit`.
- `git rebase` — replays your branch's commits on top of another branch, producing linear history instead of a merge commit. Rewrites commit hashes — never rebase commits that have already been pushed and shared.

### Remotes
- A **remote** is a named reference to another repo's URL — `origin` is just the conventional name for the primary remote.
- `git push` sends local commits to a remote branch; `git pull` = `git fetch` + `git merge` in one step.
- `git fetch` downloads remote changes without merging them into your working branch — safer than `pull` when you want to inspect first.
- **Upstream tracking** links a local branch to a remote branch, so `git push`/`git pull` work without specifying remote+branch every time. Set with `git push -u origin branch` or `git branch --set-upstream-to=origin/branch`.

### Fork vs clone
- **Clone**: copy a repo (any repo you have read access to) onto your machine; `origin` points at that same remote. You can only push back if you have write access.
- **Fork**: a GitHub feature — creates your own copy of someone else's repo under your account, which you *do* have write access to. Used for contributing to projects you don't own: fork → clone your fork → branch → PR back into the original.

### Pull requests & code review workflow
- A PR proposes merging one branch into another (commonly a feature branch into `main`), and is where review/discussion happens before merge.
- Typical solo or team flow: `main` (protected, always stable) → feature branch → commits → push → PR → review (self or team) → merge → delete branch.
- **Squash and merge** collapses all commits in the PR into one clean commit on the target branch — useful when a branch had many small "WIP" commits.

### Undoing things
- `git restore file` — discard unstaged changes to a file.
- `git reset --soft HEAD~1` — undo the last commit, keep changes staged.
- `git reset --hard HEAD~1` — undo the last commit and discard changes entirely (destructive).
- `git revert commit` — creates a *new* commit that undoes a previous one — safe for shared/pushed history, unlike reset.
- `git stash` — temporarily shelves uncommitted changes so you can switch branches cleanly, then `git stash pop` to bring them back.

### .gitignore
- A file listing patterns for files/folders git should never track (e.g. `node_modules/`, `.env`, `*.log`).
- Doesn't remove already-tracked files — for that, `git rm --cached file` after adding it to `.gitignore`.

---
