# Linux — Notes

### Filesystem Hierarchy Standard (FHS)
- `/` — root of the entire filesystem
- `/bin`, `/sbin` — essential user/system binaries (merged into `/usr` on modern distros)
- `/usr` — user programs, libraries, documentation (`/usr/bin`, `/usr/lib`, `/usr/share`)
- `/etc` — system-wide configuration files (plain text)
- `/var` — variable data: logs (`/var/log`), spool files, caches
- `/home` — per-user home directories
- `/root` — home directory for the root user
- `/tmp` — temporary files, cleared on reboot
- `/opt` — optional/third-party software packages
- `/dev` — device files (e.g. `/dev/sda`, `/dev/null`)
- `/proc` — virtual filesystem exposing kernel/process info (not real files on disk)
- `/mnt`, `/media` — mount points for filesystems (manual vs removable media)
- `/lib` — shared libraries needed by binaries in `/bin`, `/sbin`

### CLI essentials
- Navigation: `pwd`, `cd`, `ls -la`, `tree`
- File ops: `cp`, `mv`, `rm`, `touch`, `mkdir -p`, `rmdir`
- Viewing files: `cat`, `less`, `more`, `head`, `tail -f`
- Searching: `find`, `locate`, `grep`, `which`, `whereis`
- Permissions: `chmod`, `chown`, `chgrp`, `umask`
- Compression: `tar -czvf`, `tar -xzvf`, `gzip`, `zip`/`unzip`
- Networking: `ping`, `curl`, `wget`, `netstat`/`ss`, `ip a`, `traceroute`, `dig`/`nslookup`
- Process management: `ps aux`, `top`/`htop`, `kill`, `kill -9`, `nice`, `nohup`, `jobs`, `bg`/`fg`
- Disk: `df -h`, `du -sh`, `mount`, `umount`, `lsblk`
- Text processing: `grep`, `sed`, `awk`, `cut`, `sort`, `uniq`, `wc`

### Users, groups, permissions
- Every file has an owner (user) and group; permission triplet = owner/group/others, each `rwx`
- `chmod 755 file` — numeric: read=4, write=2, execute=1, summed per triplet
- `chmod u+x file` — symbolic form (u=user, g=group, o=others, a=all)
- User management: `useradd`, `usermod`, `userdel`, `passwd`
- Group management: `groupadd`, `usermod -aG groupname user`
- `/etc/passwd` — user account info; `/etc/shadow` — hashed passwords; `/etc/group` — group definitions
- `sudo` vs root login — sudo grants temporary elevated privilege per command, logged, more auditable than shared root access

### SSH hardening
- Config file: `/etc/ssh/sshd_config`
- Disable root login: `PermitRootLogin no`
- Disable password auth, use key-based only: `PasswordAuthentication no`
- Change default port from 22 (security through obscurity, not a real defense alone)
- Key-based auth: generate with `ssh-keygen`, copy public key with `ssh-copy-id user@host`
- Use `fail2ban` to block repeated failed login attempts
- Restrict which users/groups can SSH in: `AllowUsers`, `AllowGroups`
- Always `sudo systemctl restart sshd` after config changes — and keep an existing session open until you confirm the new one connects

### systemd
- `systemd` is the init system (PID 1) on most modern distros — manages services, mounts, sockets, timers
- Unit files live in `/etc/systemd/system/` (custom) and `/lib/systemd/system/` (packaged)
- Managing services: `systemctl start|stop|restart|status <service>`
- Enable at boot: `systemctl enable <service>`; disable: `systemctl disable <service>`
- Logs: `journalctl -u <service>`, `journalctl -f` (follow, like `tail -f`)
- `systemctl daemon-reload` after editing a unit file
- Unit types: `.service`, `.timer` (cron-like scheduling), `.mount`, `.socket`

---
