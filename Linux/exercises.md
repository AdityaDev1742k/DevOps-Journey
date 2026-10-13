# Linux — Exercises

Work through these hands-on — don't just read the solutions.

1. Create a directory structure `project/src`, `project/logs`, `project/config` in one command using `mkdir -p`.
2. Create a user `deploy`, add it to a new group `devops`, and confirm with `id deploy`.
3. Create a file, set permissions so the owner can read/write/execute, group can read/execute, others have no access. Verify with `ls -l` and explain the octal value.
4. Find all `.log` files under `/var/log` larger than 1MB, modified in the last 7 days.
5. Write a one-liner to find the top 5 largest files in your home directory.
6. Set up SSH key-based authentication to a remote host (or a local VM), then disable password authentication and confirm key-only login still works before closing your existing session.
7. Create a custom systemd service that runs a simple bash script on a timer (`.service` + `.timer` pair), enable it, and verify it fires with `journalctl -u yourservice`.
8. Use `find` combined with `xargs` to delete all `.tmp` files under a directory tree.
9. Monitor a process's CPU/memory live with `top`, then kill it gracefully (`SIGTERM`) vs forcefully (`SIGKILL`) and explain the difference.
10. Write a one-liner that reports current disk usage percentage for `/` and alerts (echoes a warning) if it's over 80%.

---
