# Bandit Level 4 -> Level 5

- **Date:** 2026-12-18
- **Connection:** `ssh bandit4@bandit.labs.overthewire.org -p 2220`

## Objective
Locate the only human-readable file inside `inhere` and read the password.

## Approach & Troubleshooting
1. Changed into `inhere` and listed files with `ls -la` (`-file00` through `-file09`).
2. Ran `file ./-file*` to inspect file signatures rather than guessing by name.
3. Read the ASCII text file (`./-file07`).

## Key Commands
```bash
cd inhere
file ./-file*
cat ./-file07
