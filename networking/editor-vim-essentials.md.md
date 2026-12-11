# Vi & Vim Essentials

## Modes
Vim is modal. If keys are doing weird things, hit `Esc` to go back to **Normal mode**.

- **Normal mode (`Esc`):** Default mode for moving around, deleting, copying, and running commands.
- **Insert mode (`i`, `a`, `o`):** Typing text like a normal editor.
- **Visual mode (`v`, `V`, `Ctrl+v`):** Highlighting text (character, full line, or vertical block).
- **Command-line mode (`:`):** Saving, quitting, search & replace, settings.

## Fast Navigation & Editing (Normal Mode)
- `i` / `I` — Insert before cursor / at the start of the line.
- `a` / `A` — Append after cursor / at the end of the line.
- `o` / `O` — Open a new line below / above and enter Insert mode.
- `gg` / `G` — Jump to the first line / last line of the file.
- `0` / `$` — Jump to start / end of the current line.
- `w` / `b` — Jump forward / backward word by word.
- `dd` — Delete (cut) the current line. `5dd` deletes 5 lines.
- `yy` — Yank (copy) the current line. `3yy` copies 3 lines.
- `p` / `P` — Paste below / above the cursor.
- `u` — Undo last change.
- `Ctrl + R` — Redo.
- `/pattern` — Search forward (`n` next, `N` previous).

## Saving, Quitting & Timestamps
```text
:w          Save changes without quitting
:q          Quit (fails if there are unsaved changes)
:q!         Force quit and discard all changes
:wq         Save and quit
:x          Save ONLY if changes were made, then quit
```

## Gotchas & Crash Recovery
- **`:x` vs `:wq`:** `:wq` always writes to the disk and updates the file's modification timestamp (`mtime`), even if you didn't edit anything. `:x` leaves the timestamp untouched if no edits happened. Prefer `:x` on system configs.
- **Swap file warning (`E325: ATTENTION`):** Happens if an SSH session drops or another terminal already has the file open.
  1. Check if another session is actually editing it (`ps aux | grep vim`).
  2. If it was a crash, open with `vim -r filename` to recover, save your work, and then manually remove the hidden `.filename.swp` file so the warning stops popping up.
- **Permission denied on save:** If you opened a root config without `sudo`, either quit with `:q!` and use `sudoedit /etc/file`, or force write inside Vim using `:w !sudo tee % > /dev/null`.