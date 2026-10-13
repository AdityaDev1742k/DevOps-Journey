# Linux — Top 50 Interview Questions

**Fundamentals**
1. What is the Linux boot process, step by step? — BIOS/UEFI → bootloader (GRUB) → kernel loads → `systemd`/init (PID 1) → runlevels/targets → login prompt.
2. What's the difference between a hard link and a symbolic link? — Hard link shares the same inode as the original (same data, no distinction); symlink is a separate file pointing to a path, can cross filesystems, breaks if target is deleted.
3. What is an inode? — A data structure storing metadata (permissions, owner, size, timestamps, pointers to data blocks) for a file — not the filename itself, which lives in the directory entry.
4. Difference between a process and a thread? — A process has its own memory space; threads share memory within a process and are lighter-weight.
5. What are runlevels / systemd targets? — Predefined system states (single-user, multi-user, graphical, reboot, halt); systemd uses "targets" as the modern equivalent.
6. What's the difference between `/etc/passwd` and `/etc/shadow`? — passwd holds user account info (readable by all); shadow holds hashed passwords, readable only by root.
7. Explain file permission types and how they're represented. — rwx for owner/group/others; represented symbolically (`rwxr-xr--`) or numerically (750).
8. What is `umask` and how does it work? — A mask subtracted from default permissions (666 for files, 777 for dirs) when new files/dirs are created.
9. What's the difference between `su` and `sudo`? — `su` switches to another user's full session (often root); `sudo` runs a single command with elevated privileges, logged per-command.
10. What is a zombie process? — A process that has finished executing but still has an entry in the process table because its parent hasn't read its exit status yet.

**File & process management**
11. How do you find which process is using a specific port? — `lsof -i :PORT` or `netstat -tulnp | grep PORT` or `ss -tulnp | grep PORT`.
12. Difference between `kill`, `kill -9`, and `kill -15`? — Plain `kill`/`-15` (SIGTERM) asks the process to terminate gracefully; `-9` (SIGKILL) forces immediate termination, no cleanup.
13. What does `nohup` do? — Runs a command immune to hangups, so it keeps running after the terminal session closes.
14. Difference between `nohup command &` and `disown`? — `nohup` prevents SIGHUP from being sent; `disown` removes a job from the shell's job table so it won't receive signals sent to the shell, without needing to have used nohup at launch.
15. How do you find the largest files in a directory tree? — `du -ah . | sort -rh | head -n 10`.
16. What's the difference between `find` and `locate`? — `find` searches the filesystem live (slower, always current); `locate` searches a prebuilt index (fast, can be stale until `updatedb` runs).
17. How do you check disk usage and free space? — `df -h` for filesystem-level usage; `du -sh` for a directory/file's size.
18. What is a daemon? — A background process not attached to a terminal, typically started at boot, providing a service (e.g. `sshd`, `crond`).
19. How do you schedule a recurring job? — `cron` via `crontab -e`, or a systemd `.timer` unit for more modern control/logging.
20. What's the difference between hard and soft links regarding disk space and deletion? — Deleting the original file leaves a hard link intact (data persists until all hard links are gone); a symlink becomes a dangling/broken link.

**Permissions & security**
21. How do you change file ownership? — `chown user:group file`.
22. What does the sticky bit do? — On a directory (e.g. `/tmp`), only the file's owner (or root) can delete/rename files inside, even if others have write access to the directory.
23. What are SUID and SGID? — SUID: executable runs with the file owner's privileges rather than the invoking user's; SGID: runs with the group's privileges, or on a directory, new files inherit the directory's group.
24. How do you find files with SUID set (a common security audit task)? — `find / -perm -4000 -type f 2>/dev/null`.
25. What is SELinux/AppArmor? — Mandatory access control systems that enforce security policies beyond standard Unix permissions, restricting what processes can do even if running as root.
26. How would you harden SSH access? — Disable root login and password auth, use key-based auth, change default port, restrict allowed users, use fail2ban.
27. What's the principle of least privilege and how does it apply on Linux? — Grant only the minimum access needed; use sudo instead of shared root, scoped groups instead of blanket permissions.
28. How do you audit failed login attempts? — Check `/var/log/auth.log` (Debian/Ubuntu) or `/var/log/secure` (RHEL/CentOS), or use `journalctl -u sshd`.
29. What is a firewall tool commonly used on Linux? — `iptables` (lower-level) or `ufw`/`firewalld` (higher-level wrappers).
30. How do you rotate logs to prevent disk from filling up? — `logrotate`, configured via `/etc/logrotate.conf` and `/etc/logrotate.d/`.

**Networking**
31. How do you check your IP address? — `ip a` (modern) or `ifconfig` (legacy).
32. Difference between TCP and UDP? — TCP is connection-oriented, reliable, ordered; UDP is connectionless, faster, no delivery guarantee.
33. How do you test connectivity to a host/port? — `ping` for reachability; `telnet host port` or `nc -zv host port` for a specific port.
34. What does `traceroute` show? — The path (hops) packets take to reach a destination, useful for diagnosing where latency/failure occurs.
35. How do you resolve a domain name manually? — `dig domain.com` or `nslookup domain.com`.
36. What's the difference between `curl` and `wget`? — Both fetch content over HTTP(S); curl is more flexible for APIs/scripting (supports more protocols, easier to inspect headers), wget is simpler for downloading files recursively.
37. How do you view active network connections? — `ss -tulnp` (modern) or `netstat -tulnp` (legacy).
38. What is `/etc/hosts` used for? — Local, manual hostname-to-IP mappings, checked before DNS.
39. What is a reverse proxy, conceptually? — A server that sits in front of backend servers, forwarding client requests to them (e.g. Nginx forwarding to app servers).
40. How would you check what's causing high network usage on a box? — Tools like `iftop` or `nload` for real-time bandwidth per connection.

**systemd & services**
41. How do you check if a service is running? — `systemctl status servicename`.
42. How do you view logs for a specific service? — `journalctl -u servicename`.
43. What's the difference between `systemctl enable` and `systemctl start`? — `enable` makes it start automatically at boot; `start` runs it right now — they're independent, you often want both.
44. How would you create a custom systemd service? — Write a unit file in `/etc/systemd/system/`, run `systemctl daemon-reload`, then `enable`/`start` it.
45. What's a systemd target? — A synchronization point representing a system state (like a runlevel), e.g. `multi-user.target`, `graphical.target`.

**Scenario / troubleshooting**
46. A server's disk is almost full — how do you find what's consuming space? — `du -sh /* | sort -rh` from root (or per suspect directory), check `/var/log` growth, large core dumps, old kernels.
47. A service won't start — how do you debug it? — `systemctl status service` for the immediate error, then `journalctl -u service` for full logs; check config file syntax; check permissions on files it needs.
48. Load average is high — how do you investigate? — `top`/`htop` to see which process is consuming CPU; `uptime` to see the load numbers; check if it's CPU-bound, I/O-bound (`iostat`), or memory-bound (`free -h`, swapping).
49. You can't SSH into a server — what do you check? — Network reachability (`ping`), whether sshd is running (`systemctl status sshd` if you have console access), firewall rules, correct key/permissions on `~/.ssh`.
50. How do you find out who deleted a file? — Linux doesn't track this by default; would require `auditd` configured beforehand to log file deletion events, or checking shell history / sudo logs if the actor used sudo.

---
