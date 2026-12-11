# I/O Redirection & Pipes (0 - 1 - 2 Logic)

## Standard Streams
Every Linux process opens three default data streams:
- **`0` (`stdin`):** Standard input (keyboard by default).
- **`1` (`stdout`):** Standard output (normal command output printed to terminal).
- **`2` (`stderr`):** Standard error (error messages printed to terminal).

## Redirection Operators

```bash
# Overwrite stdout to a file (1> is the same as >)
ls -l /etc > etc-list.txt

# Append stdout to a file without deleting existing content
echo "10.0.0.5 web-01" >> /etc/hosts

# Redirect ONLY errors (stderr) to a log file
grep -rn "error" /var/log 2> errors.log

# Hide noisy "Permission denied" errors when searching as a regular user
find / -name "*.conf" 2>/dev/null

# Redirect BOTH stdout and stderr to the same file (modern syntax)
./backup_script.sh &> backup.log

# Classic POSIX syntax for redirecting both (order matters!)
./backup_script.sh > backup.log 2>&1

# Feed a file into a command as stdin
wc -l < /etc/passwd
```

## Pipes (`|`) and `tee`
Pipes pass the **stdout (`1`)** of one command directly into the **stdin (`0`)** of the next command.

```bash
# Chain commands together
ss -tulnp | grep :22

# Save output to a file AND see it on screen at the same time
ip a | tee network-info.txt

# Append with tee (-a)
df -h | tee -a disk-report.txt
```

## Gotchas
- **Order matters in `2>&1`:** Always put `> file` first, then `2>&1`. Writing `2>&1 > file` sends stderr to the screen and only stdout to the file.
- Pipes (`|`) only pass `stdout`, not `stderr`. If you want errors to go through a pipe too, use `|&` (e.g., `command |& grep -i fail`).