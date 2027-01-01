## Quick Reference Table
| Action | Command |
| :--- | :--- |
| Find a command when you **don't know its name** | `apropos <keyword>` or `man -k <keyword>` |
| Get a **1-line summary** of a command | `whatis <command>` |
| Read the **full manual** of a command | `man <command>` |
| See **quick options/flags** (short help) | `<command> --help` |
| Check **what type** a command is (alias, built-in, file) | `type -a <command>` |
| Find the **exact file path** of a command | `which <command>` |

---

## How to Use Them (Examples)

### 1. Don't know the command name? (`apropos`)
Search by keyword in manual descriptions:
```bash
apropos password
apropos "copy files"
````

_(Tip:_ _`apropos`_ _is the exact same as_ _`man -k`__.)_
  

### 2. Forgot what a command does? (`whatis`)

Get a single, simple line explaining it:
  

```bash
whatis ls
whatis stat
```

### 3. Need full details or flags? (`man`)

Open the official manual page:
  

```bash
man cp
```

**Pro shortcuts** **_inside_** **a** **`man`** **page:**
  

|**Action**|**Key**|
|---|---|
|**Search** for a word or flag (e.g., `/-r`)|`/` + word + `Enter`|
|Go to the **next** match|`n`|
|Go to the **previous** match|`N`|
|Scroll down / up|`Space` / `b` (or arrow keys)|
|**Quit** the manual|`q`|

### 4. Just want a fast reminder? (`--help`)

Most commands show a short summary of options without opening a full manual:
  

```bash
ls --help
rm --help
```

### 5. Is it an alias or a real program? (`type -a`)

See every version of a command (useful when something behaves weirdly):

```bash
type -a ls
type -a cd
```

