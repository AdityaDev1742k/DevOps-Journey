# Bash Scripting — Cheatsheet

```bash
#!/bin/bash
set -euo pipefail   # exit on error, unset var, or pipe failure

# Variables
NAME="value"
echo "${NAME}"
NOW=$(date)
export VAR=value

# Positional args
$0    # script name
$1    # first arg
$#    # arg count
$@    # all args
$?    # last exit code

# Conditionals
if [ -f "$FILE" ]; then echo "exists"; fi
if [[ "$STATUS" == "running" ]]; then echo ok; fi
[ -z "$VAR" ]   # true if empty
[ -n "$VAR" ]   # true if non-empty

# Loops
for f in *.log; do echo "$f"; done
while [ "$COUNT" -lt 10 ]; do ((COUNT++)); done
until [ "$DONE" = "true" ]; do sleep 1; done

# Case
case "$1" in
  start) echo starting ;;
  stop)  echo stopping ;;
  *)     echo "usage: $0 start|stop" ;;
esac

# Functions
greet() {
  local name=$1
  echo "Hello, $name"
}
result=$(greet "World")

# Arrays
arr=(a b c)
echo "${arr[@]}"      # all elements
echo "${#arr[@]}"      # length
arr+=(d)               # append

# Text processing
grep -rn "pattern" .
sed -i 's/old/new/g' file
awk '{print $1}' file
cut -d: -f1 /etc/passwd
sort file | uniq
wc -l file

# Error handling
trap 'echo cleanup' EXIT
command || { echo "failed" >&2; exit 1; }

# Redirection
command > out.txt 2>&1
command 2> errors.txt
command < input.txt
command1 | command2

# Debugging
bash -x script.sh
```
