# Bandit Level 2 -> Level 3

- **Date:** 2026-12-18
- **Connection:** `ssh bandit2@bandit.labs.overthewire.org -p 2220`

## Objective
Read the password for the next level from `--spaces in this filename--` in the home directory.

## Approach & Troubleshooting
1. Listed the directory with `ls`.
2. Quoted the filename and prefixed it with `./` so leading `--` is not parsed as CLI flags and spaces do not split arguments.

## Key Commands
```bash
ls -la
cat "./--spaces in this filename--"
