# Linux — Cheatsheet

```
# Navigation
pwd                         # current directory
cd -                        # previous directory
ls -la                      # list all, long format

# Files
touch file                  # create empty file / update timestamp
mkdir -p a/b/c               # create nested dirs
cp -r src dest               # copy recursively
mv old new                  # move/rename
rm -rf dir                  # remove recursively, force

# Viewing
cat file
less file                   # paged view
tail -f file                # follow live updates
head -n 20 file

# Searching
find /path -name "*.log" -mtime -1
grep -rn "pattern" /path
which command

# Permissions
chmod 755 file
chmod u+x file
chown user:group file

# Processes
ps aux | grep name
top / htop
kill -9 PID
nohup command &

# Disk
df -h
du -sh *
lsblk

# Networking
ip a
ping host
curl -I url
ss -tulnp

# systemd
systemctl status service
systemctl restart service
systemctl enable service
journalctl -u service -f

# Compression
tar -czvf archive.tar.gz dir/
tar -xzvf archive.tar.gz

# Users
useradd -m username
passwd username
usermod -aG groupname username
```
