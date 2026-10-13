# Git & GitHub — Top 50 Interview Questions

**Fundamentals**
1. What is Git, and how is it different from a centralized VCS like SVN? — Git is distributed; every clone has the full history and can work offline, whereas centralized VCS requires a connection to a central server for most operations.
2. What is a commit? — An immutable snapshot of the repo at a point in time, identified by a SHA-1 hash, with a message, author, and parent pointer(s).
3. What's the difference between `git add` and `git commit`? — `add` stages changes (prepares them); `commit` permanently records the staged snapshot into history.
4. What is the staging area (index)? — An intermediate area between working directory and repo history, letting you control exactly what goes into the next commit.
5. What does `HEAD` refer to? — A pointer to the current commit/branch you have checked out.
6. What is a branch, technically? — A lightweight, movable pointer to a commit — not a copy of the codebase.
7. What's the difference between `git fetch` and `git pull`? — `fetch` downloads remote changes without merging; `pull` fetches and immediately merges (or rebases, with `--rebase`) into your current branch.
8. What is a detached HEAD state? — When `HEAD` points directly to a commit instead of a branch — commits made here aren't attached to any branch and can be lost unless you create a branch from that point.
9. What's the difference between `git diff` and `git status`? — `status` summarizes what's changed/staged/untracked; `diff` shows the actual line-by-line changes.
10. What is `.gitignore` and how does it work? — A file of patterns for paths git should never track; doesn't affect already-tracked files.

**Branching & merging**
11. What's the difference between merge and rebase? — Merge preserves both histories and creates a merge commit; rebase replays your commits on top of another branch for a linear history, rewriting commit hashes.
12. When should you avoid rebasing? — On commits that have already been pushed and others may have based work on — rebasing rewrites history and breaks others' clones.
13. What is a fast-forward merge? — When the target branch hasn't diverged, git just moves the branch pointer forward — no merge commit needed.
14. How do you resolve a merge conflict? — Open the conflicted file, resolve the marked sections manually, then `git add` the file and complete the commit (or `git rebase --continue` if mid-rebase).
15. What's the difference between `git merge` and `git merge --no-ff`? — `--no-ff` forces a merge commit even when a fast-forward is possible, preserving the fact that a feature branch existed.
16. How do you delete a branch locally and remotely? — `git branch -d name` (local, safe); `git push origin --delete name` (remote).
17. What's the difference between `-d` and `-D` when deleting a branch? — `-d` refuses if the branch has unmerged commits; `-D` force-deletes regardless.
18. What is cherry-picking? — Applying a specific commit from one branch onto another, without merging the whole branch.
19. How do you rename a branch? — `git branch -m old new` (locally); then push the new name and delete the old one remotely.
20. What is `git switch` vs `git checkout`? — `switch` is a newer, more focused command just for changing branches; `checkout` is older and overloaded (also used for restoring files, detached HEAD, etc.).

**Remotes & collaboration**
21. What does `origin` mean in git? — Just the conventional default name for a repo's primary remote — not a special keyword.
22. What's the difference between `git clone` and `git init`? — `clone` copies an existing remote repo (with history) to your machine; `init` creates a brand-new, empty local repo.
23. What is upstream tracking, and why does `git push` sometimes fail with "no tracking information"? — Tracking links a local branch to a specific remote branch; without it git doesn't know where to push/pull by default — fix with `git push -u origin branch` or `git branch --set-upstream-to`.
24. What's the difference between fork and clone? — Clone copies a repo to your machine; fork creates your own remote copy on GitHub of someone else's repo, giving you write access, typically used to contribute upstream via a PR.
25. What is a pull request? — A GitHub (not git) feature — a request to merge one branch into another, with a space for review/discussion before merging.
26. How do multiple people avoid overwriting each other's work? — Via branches, PRs, and code review; git also refuses a push if your local branch is behind the remote, forcing you to pull/rebase first.
27. What's a "protected branch"? — A GitHub setting preventing direct pushes to a branch (commonly `main`), requiring changes to go through PRs, often with required reviews/status checks.
28. What is `git remote -v` for? — Lists configured remotes and their URLs (fetch/push).
29. How do you change a remote's URL (e.g. switching from HTTPS to SSH)? — `git remote set-url origin new-url`.
30. What happens if you `git push` and someone else has pushed since your last pull? — Git rejects the push (non-fast-forward error); you need to pull/rebase and resolve any conflicts first.

**Undoing & history**
31. Difference between `git reset` and `git revert`? — `reset` moves the branch pointer and rewrites history (dangerous if pushed); `revert` creates a new commit that undoes a previous one, safe for shared history.
32. What are the three modes of `git reset`? — `--soft` (undo commit, keep changes staged), `--mixed` (default; undo commit, unstage changes), `--hard` (undo commit, discard changes entirely).
33. How do you undo a commit that's already been pushed? — Use `git revert`, not `reset` — it doesn't rewrite shared history.
34. What does `git stash` do? — Temporarily shelves uncommitted changes so you can switch context, restorable later with `git stash pop` or `git stash apply`.
35. How do you view the commit history for a specific file? — `git log -- filename` or `git log -p -- filename` for the actual diffs.
36. What's the difference between `git stash pop` and `git stash apply`? — `pop` applies and removes the stash entry; `apply` applies but keeps it in the stash list.
37. How do you find which commit introduced a bug? — `git bisect` — binary-searches through history by testing commits marked good/bad.
38. What does `git blame file` show? — Which commit/author last modified each line of a file.
39. How do you amend the last commit (e.g. fix a typo in the message or add a forgotten file)? — `git commit --amend`.
40. How would you recover a commit after a `git reset --hard`? — `git reflog` shows a log of where HEAD has pointed, including "lost" commits, which can be recovered with `git checkout` or `git reset` back to that hash (until garbage collected).

**Scenario / practical**
41. You accidentally committed a secret/API key — what do you do? — Remove it from the code, rotate/revoke the actual credential immediately (assume it's compromised), and if needed use tools like `git filter-repo` or BFG to scrub it from history — note that simply deleting in a new commit does NOT remove it from history.
42. Your feature branch is far behind `main` — how do you update it? — `git checkout feature && git fetch && git rebase origin/main` (or merge, depending on team convention).
43. You have merge conflicts across many files — general approach? — Resolve one file at a time, use `git status` to track remaining conflicts, test after resolving, then stage and commit/continue.
44. How do you squash multiple commits into one before merging? — Interactive rebase: `git rebase -i HEAD~n`, mark commits as `squash`/`fixup`.
45. What's your branching strategy for a personal or small-team project? — A simplified trunk-based flow: `main` always stable, short-lived feature branches, PR + self/peer review, merge, delete branch.
46. How would you set up a repo so nobody can push directly to `main`? — Enable branch protection rules on GitHub for `main`, requiring PRs (and optionally reviews/checks) before merging.
47. What's the difference between a lightweight tag and an annotated tag? — Lightweight is just a named pointer to a commit; annotated is a full object with its own message, tagger, and date — recommended for releases.
48. How do you see what changed between two branches before merging? — `git diff branch1..branch2` or review the PR's "Files changed" tab on GitHub.
49. What is `git log --graph --oneline --all` useful for? — Visualizing branch and merge structure in the terminal as an ASCII graph.
50. How would you explain your git workflow in an interview? — Feature branch per change → commit with clear messages → push → open PR → self/peer review the diff → merge → delete branch → sync local `main`; protects `main`, keeps history traceable, and mirrors real team practice.

---
