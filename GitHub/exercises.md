# Git & GitHub — Exercises

1. Initialize a new repo, make three commits, then use `git log --oneline` to view compact history.
2. Create a feature branch, make a change, commit it, and merge it back into `main` — observe whether it was a fast-forward or a merge commit.
3. Deliberately create a merge conflict (edit the same line on two branches), resolve it manually, and complete the merge.
4. Make a commit, then undo it three ways in three separate practice repos: `git reset --soft`, `git reset --hard`, and `git revert`. Compare what `git log` and your working directory look like after each.
5. Use `git stash` to shelve in-progress changes, switch branches, come back, and pop the stash.
6. Set up a `.gitignore` for a project, confirm ignored files don't show up in `git status`, then intentionally track-and-untrack a file with `git rm --cached`.
7. Practice the fork workflow: fork a small public repo, clone your fork, make a change on a branch, push, and open a PR back to the original (even if you don't intend to actually merge it).
8. Push a branch without `-u`, observe the "no tracking information" error on `pull`, then fix it with `git branch --set-upstream-to`.
9. Create two branches, delete one locally (merged) with `-d` and try deleting an unmerged one to see git's safety warning; then force it with `-D` in a throwaway repo to understand the risk.
10. Use `git log --graph --oneline --all` to visualize branch/merge history in a repo with a few merges.

---
