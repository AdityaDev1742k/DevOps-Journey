# Bash Scripting — Top 50 Interview Questions

**Fundamentals**
1. What does the shebang line do? — Tells the OS which interpreter should execute the script (e.g. `#!/bin/bash`).
2. How do you make a script executable? — `chmod +x script.sh`.
3. What's the difference between `sh` and `bash`? — `sh` is the POSIX-standard shell (or a symlink to one); `bash` is a specific, more feature-rich shell — bash scripts using bash-only features may not run correctly under plain `sh`.
4. What is `$?` — The exit status of the last executed command (0 = success).
5. What's the difference between single and double quotes? — Single quotes are literal (no variable expansion); double quotes allow variable/command expansion (`$VAR`, `$(cmd)`).
6. What does `$0` represent? — The name of the script itself (or shell) as invoked.
7. Difference between `$*` and `$@`? — Mostly equivalent, but `"$@"` preserves each argument as a separate word (correctly handles args with spaces) while `"$*"` treats them as one combined string.
8. What is command substitution? — Capturing a command's output into a variable: `var=$(command)`.
9. How do you comment out multiple lines in bash? — No native block comment; use `#` per line, or a `: <<'END' ... END` here-doc trick.
10. What does `#!/usr/bin/env bash` do differently from `#!/bin/bash`? — Uses `env` to find `bash` in the user's `PATH`, more portable across systems where bash isn't always at `/bin/bash`.

**Variables & scope**
11. How do you declare a read-only variable? — `readonly VAR=value`.
12. What's the difference between a local and global variable in a function? — By default all variables are global; use `local var=value` inside a function to scope it to that function.
13. How do you set a default value for a variable if it's unset? — `${VAR:-default}`.
14. How do you check if a variable is set? — `[ -z "$VAR" ]` (true if empty/unset) or `[ -n "$VAR" ]` (true if set and non-empty).
15. What does `export` do? — Makes a variable available to child processes spawned from the current shell.
16. How do you get the length of a string? — `${#VAR}`.
17. How do you do substring extraction? — `${VAR:start:length}`.
18. How do you do string replacement in a variable without sed? — `${VAR/old/new}` (first match) or `${VAR//old/new}` (all matches).
19. What does `${VAR^^}` do? — Converts the variable's value to uppercase (bash 4+); `${VAR,,}` for lowercase.
20. What's the difference between `env`, `export`, and `set`? — `env` shows/runs with a modified environment; `export` marks a shell variable to be passed to child processes; `set` shows/sets shell options and positional parameters.

**Control flow**
21. Difference between `[ ]` and `[[ ]]`? — `[[ ]]` is a bash keyword supporting `&&`, `||`, pattern/regex matching, and doesn't word-split unquoted variables — generally safer and preferred in bash scripts.
22. How do you check if a file exists? — `[ -f "$FILE" ]`.
23. How do you check if a directory exists? — `[ -d "$DIR" ]`.
24. What does `-z` and `-n` test for? — `-z` true if string is empty; `-n` true if string is non-empty.
25. How do you write an infinite loop? — `while true; do ... done`.
26. What's the difference between `break` and `continue`? — `break` exits the loop entirely; `continue` skips to the next iteration.
27. How do you loop over the output of a command? — `for line in $(command); do ... done` (word-splits) or safer: `command | while read -r line; do ... done`.
28. What does `case` offer over `if/elif`? — Cleaner syntax for matching one variable against multiple patterns, supports wildcards.
29. How do you exit a script early with a specific status code? — `exit N`.
30. What happens if you don't use `set -e` and a command in the middle of your script fails? — The script continues executing subsequent commands regardless, which can cause cascading failures — this is why `set -e` matters for production scripts.

**Functions**
31. How do you define a function in bash? — `name() { commands; }` or `function name { commands; }`.
32. How do functions receive arguments? — Same as scripts: `$1`, `$2`, `$#`, etc., scoped to that function call.
33. How does a function "return" a value? — `return` only sets an exit status (0-255); to get actual data out, `echo` it and capture via command substitution: `result=$(myfunc)`.
34. Can functions be recursive in bash? — Yes, though bash has no built-in recursion depth optimization — deep recursion isn't idiomatic bash.
35. How do you call a function before it's defined? — You can't — functions must be defined before they're called, top to bottom, unlike some other languages.

**Text processing**
36. Difference between `grep`, `sed`, and `awk`, at a glance? — `grep` finds lines matching a pattern; `sed` transforms text (substitution, deletion) stream-wise; `awk` is a full pattern-action language, strongest for columnar/structured data.
37. How do you do in-place file editing with sed? — `sed -i 's/old/new/g' file`.
38. How do you print a specific column from a file with awk? — `awk '{print $N}' file`.
39. How do you count lines/words/characters in a file? — `wc -l/-w/-c file`.
40. How do you find and replace text across multiple files? — `sed -i 's/old/new/g' *.txt` or combined with `find`: `find . -name "*.txt" -exec sed -i 's/old/new/g' {} +`.

**Error handling & debugging**
41. What does `set -e` do, and what's a common gotcha? — Exits on any command failure; gotcha: it does NOT trigger inside conditionals (`if command; then`) or when a command is part of `&&`/`||`, since those already handle the exit code.
42. What does `set -u` protect against? — Silently using an unset/typo'd variable (which would otherwise expand to empty string).
43. What does `set -o pipefail` fix? — Without it, a pipeline's exit code is only that of the last command, so `false | true` looks successful — pipefail makes the pipeline fail if any stage fails.
44. What is a `trap` used for? — Running cleanup code when a script exits or receives a signal, e.g. `trap 'rm -f "$TMPFILE"' EXIT`.
45. How do you debug a script line by line? — Run with `bash -x script.sh` (prints each command before executing) or add `set -x`/`set +x` around a suspect section.

**Practical / scenario**
46. Write a one-liner to check if a process is running by name. — `pgrep -x processname` (exit code 0 if found) or `ps aux | grep processname`.
47. How would you write a script that only runs if it's not already running (avoid duplicate cron runs)? — Use a lock file: check if it exists (and the PID inside is still alive) before proceeding, create it at start, remove it via `trap ... EXIT`.
48. How do you pass a script's output to another script/command? — Pipe it: `./script.sh | othercommand`, or capture with `$(./script.sh)`.
49. How would you validate required arguments were passed to a script? — Check `$#` against expected count, or check each `$1`, `$2` individually with `-z`, printing usage and exiting 1 if missing.
50. What's the difference between running a script as `./script.sh` vs `source script.sh` (or `. script.sh`)? — `./script.sh` runs in a new subshell — variables/functions defined don't persist in your current shell; `source`/`.` runs it in the current shell, so variables, functions, and `cd`s persist afterward — this is how `.bashrc` gets loaded.

---
