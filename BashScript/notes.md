# Bash Scripting — Notes

### Script basics
- Start every script with a shebang: `#!/bin/bash` — tells the OS which interpreter to use.
- Make it executable: `chmod +x script.sh`, then run with `./script.sh`.
- Comments start with `#`.
- Exit codes: `0` = success, non-zero = failure/error; check the last command's exit code with `$?`.

### Variables
- No spaces around `=`: `NAME="value"`.
- Access with `$NAME` or `${NAME}` (braces avoid ambiguity, e.g. `${NAME}_suffix`).
- Command substitution: `NOW=$(date)` (preferred over legacy backticks).
- Environment vs local variables: `export VAR` makes it available to child processes.
- Special variables: `$0` (script name), `$1`-`$9` (positional args), `$#` (arg count), `$@`/`$*` (all args), `$?` (last exit code), `$$` (current PID).

### Control flow
- `if`/`elif`/`else`/`fi`, condition in `[ ]` or `[[ ]]` (`[[ ]]` is bash-specific, supports `&&`/`||`/pattern matching, generally preferred).
- Numeric comparisons: `-eq`, `-ne`, `-gt`, `-lt`, `-ge`, `-le`.
- String comparisons: `=`, `!=`, `-z` (empty), `-n` (non-empty).
- File tests: `-f` (regular file exists), `-d` (directory exists), `-e` (exists), `-r`/`-w`/`-x` (readable/writable/executable).
- Loops: `for var in list; do ... done`; `while [ condition ]; do ... done`; `until` (opposite of while).
- `case` statement for multi-branch matching, cleaner than long if/elif chains for pattern matching.

### Functions
- Define: `name() { ... }` or `function name { ... }`.
- Arguments inside a function are `$1`, `$2`, etc. — independent of the script's own `$1`.
- `return N` sets an exit status (0-255), doesn't "return" data like other languages — use `echo` + command substitution to get a value out: `result=$(myfunc)`.
- Local variables: use `local var=value` inside functions to avoid polluting global scope.

### Text processing
- `grep` — search for patterns; `-r` recursive, `-i` case-insensitive, `-v` invert match, `-c` count, `-n` show line numbers.
- `sed` — stream editor; `sed 's/old/new/g' file` for substitution, `-i` to edit in place.
- `awk` — pattern-action text processor; `awk '{print $2}'` prints the 2nd whitespace-separated field; very powerful for structured/columnar data.
- `cut` — extract fields by delimiter: `cut -d: -f1 /etc/passwd`.
- `sort`, `uniq` — sort lines, remove duplicates (uniq only removes *adjacent* duplicates, so sort first, or use `sort -u`).
- `wc` — word/line/byte count (`-l` for lines).
- `tr` — translate/delete characters: `tr 'a-z' 'A-Z'`.

### Arrays
- Declare: `arr=(a b c)` — no commas.
- Access all: `${arr[@]}`; single element: `${arr[0]}`; length: `${#arr[@]}`.
- Append: `arr+=(newitem)`.
- Associative arrays (bash 4+): `declare -A map; map[key]=value`.

### Error handling
- `set -e` — exit immediately if any command fails.
- `set -u` — treat unset variables as an error.
- `set -o pipefail` — a pipeline fails if *any* command in it fails, not just the last.
- Common combo at the top of production scripts: `set -euo pipefail`.
- `trap 'cleanup' EXIT` — run a function on script exit (success, error, or signal) — useful for cleanup (temp files, locks).
- Redirect errors to stderr: `echo "message" >&2`.

### I/O redirection & pipes
- `>` overwrite, `>>` append, `<` read from file.
- `2>` redirects stderr; `2>&1` merges stderr into stdout; `> file 2>&1` sends both to a file.
- `|` pipes one command's stdout into the next command's stdin.
- `/dev/null` — discard output: `command > /dev/null 2>&1`.

---
