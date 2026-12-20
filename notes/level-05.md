# Bandit Level 5 -> Level 6

- **Date:** 2026-12-18
- **Connection:** `ssh bandit5@bandit.labs.overthewire.org -p 2220`

## Objective
Find a non-executable, human-readable file of exactly 1033 bytes somewhere under `inhere`.

## Approach & Troubleshooting
1. Inspected `inhere` and saw many `maybehere*` subdirectories, making manual checks impractical.
2. Filtered with `find` by file type, exact byte size (`1033c`), and non-executable permission (`! -executable`).
3. Read the matching file (`/home/bandit5/inhere/maybehere07/.file2`).

## Key Commands
```bash
find ~/inhere -type f -size 1033c ! -executable
cat /home/bandit5/inhere/maybehere07/.file2
