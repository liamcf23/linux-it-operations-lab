# 01 — Filesystem management

**Status:** ✅ Practiced

Foundations for working on any Linux server: moving around the filesystem, creating and organizing files and directories, and using Bash features to do it efficiently.

## Commands practiced

### Navigation

| Command | Purpose |
|---|---|
| `pwd` | Show the current directory |
| `ls` | List files and directories |
| `cd` | Change directory |
| `cd ..` | Go up one level |
| `~` | Reference the home directory |
| `.` | Reference the current directory |
| `tree` | Display directory hierarchies |

### File and directory management

| Command | Purpose |
|---|---|
| `mkdir` | Create a directory |
| `mkdir -p` | Create nested directory structures |
| `touch` | Create files |
| `cp -r` | Copy directories recursively |
| `mv` | Move or rename files |
| `mv -i` | Move with confirmation before overwriting |
| `rm -i` | Delete with confirmation |
| `nano` | Edit files from the terminal |
| `cat` | Display file contents |

### Bash shell operations

- Brace expansion
- Wildcards (`*`)
- Absolute vs. relative paths
- Creating multiple directories in one command

## Practical example: building this repository

The structure of this lab was created from the terminal using brace expansion:

```bash
mkdir -p linux-it-operations-lab/{01-filesystem-management,02-incident-management,03-system-information}
cd linux-it-operations-lab
mkdir -p 02-incident-management/{backups,incidents,logs,reports}
touch README.md
tree
```

**Why it matters in IT operations:** consistent directory structures are what make logs, backups and incident evidence easy to find under pressure. Using `-i` flags with `mv` and `rm` is a habit that prevents accidental data loss on shared systems.

## Previous exercises

Earlier practice exercises (directory organization drills) are kept in `previous-exercises/`.
