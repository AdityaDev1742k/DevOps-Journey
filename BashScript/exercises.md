# Bash Scripting — Exercises

1. Write a script that takes a filename as `$1` and prints an error + exits 1 if the file doesn't exist.
2. Write a function that takes two numbers as arguments and echoes their sum; call it and capture the result in a variable.
3. Write a script using a `for` loop to rename all `.txt` files in a directory to `.bak`.
4. Write a health-check script: curl a URL, check the HTTP status code, print UP/DOWN, exit with the right status code.
5. Write a log-rotation script: if a log file exceeds a size threshold, archive it with a date suffix and start a fresh empty file.
6. Write a script using `awk` to sum a column of numbers from a CSV file.
7. Write a script that reads a file line by line (`while read line`) and processes each line somehow (e.g. counts words).
8. Write a disk-space monitor: if usage on `/` exceeds a threshold, echo a warning (and imagine sending an alert).
9. Write a script with `set -euo pipefail` and a `trap` that cleans up a temp file on exit, even if the script errors out partway through.
10. Write a script that accepts a variable number of arguments and loops through them with `for arg in "$@"`.
11. Use an associative array to count occurrences of each word in a text file.
12. Write a `case` statement that takes a service action (`start`/`stop`/`restart`/`status`) as `$1` and echoes what it would do (skeleton for a real init script).

---
