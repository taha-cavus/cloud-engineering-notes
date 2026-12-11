# CLI Shortcuts & Finding Commands

## Terminal Shortcuts
Don't use arrow keys or backspace to fix long commands. Use these until they become muscle memory:

- `Ctrl + A` / `Ctrl + E` — Jump to the start / end of the line.
- `Ctrl + U` — Cut everything from the cursor to the start of the line (great for clearing a wrong password or broken command).
- `Ctrl + K` — Cut everything from the cursor to the end of the line.
- `Ctrl + W` — Delete one word backwards.
- `Ctrl + Y` — Paste back whatever you just cut with `Ctrl + U/K/W`.
- `Ctrl + R` — Reverse search command history. Press `Ctrl + R` again to cycle through older matches.
- `Ctrl + L` — Clear screen (faster than typing `clear`).
- `Ctrl + C` — Kill the currently running process.
- `Ctrl + D` — Exit the current shell / logout.
- `Alt + .` (or `Esc` then `.`) — Paste the last argument from the previous command. Example: after `mkdir /var/tmp/test-dir`, type `cd ` and hit `Alt + .` to jump right in.

## Finding Commands & Docs Like a Pro
When you don't know the exact command or flag, check locally before searching online:

```bash
# Quick one-line description of a command
whatis passwd

# Search all man pages by keyword (same as man -k)
apropos "network interface"
man -k partition

# Check where a binary lives or if something is an alias/builtin
which ss
type cd

# Fast flag lookup without opening the full manual
grep --help | head -n 30
```

## Man Page Sections (1 - 5 - 8 Logic)
Some keywords exist in multiple man sections (for example, `passwd` is both a command and a config file). Always check the section number in parentheses like `passwd(1)` vs `passwd(5)`:

- **Section 1:** Regular user commands (`ls`, `grep`, `passwd`).
- **Section 5:** Configuration files and file formats (`/etc/passwd`, `/etc/fstab`, `sshd_config`).
- **Section 8:** System administration / root commands (`useradd`, `fdisk`, `ss`, `systemctl`).

```bash
# Open the command manual (Section 1)
man 1 passwd

# Open the file format manual for /etc/passwd (Section 5)
man 5 passwd

# Check all sections where a keyword appears
whatis passwd
```

## Gotchas
- If `whatis` or `apropos` returns "nothing appropriate" on a fresh VM, the man database isn't built yet. Fix it with: `sudo mandb`.
- Inside `man`, use `/keyword` to search forward, `n` for next match, `N` for previous match, and `q` to quit.