# Bandit Level 7 -> Level 8

- **Date:** 2026-12-19
- **Connection:** `ssh bandit7@bandit.labs.overthewire.org -p 2220`

## Objective
Extract the password located next to `millionth` in `data.txt`.

## Approach & Troubleshooting
1. Filtered `data.txt` for the target keyword with `grep` instead of paging through the whole file.

## Key Commands
```bash
grep "millionth" data.txt
