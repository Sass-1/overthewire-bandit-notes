# Bandit Level 0 -> Level 1

- **Date:** 2026-12-18
- **Connection:** `ssh bandit0@bandit.labs.overthewire.org -p 2220`

## Objective
Read the password for the next level from the `readme` file in the home directory.

## Approach & Troubleshooting
1. Connected to the lab host over SSH.
2. Listed the home directory with `ls` and located `readme`.
3. Displayed its contents with `cat readme`.

## Key Commands
```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
ls -la
cat readme
