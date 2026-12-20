# Bandit Level 3 -> Level 4

- **Date:** 2026-12-18 
- **Connection:** `ssh bandit3@bandit.labs.overthewire.org -p 2220`

## Objective
Find the password for the next level in a hidden file inside the `inhere` directory.

## Approach & Troubleshooting
1. Entered `inhere` with `cd inhere`.
2. A plain `ls` showed no entries.
3. Used `ls -la` to reveal dotfiles, then read `...Hiding-From-You` using `./`.

## Key Commands
```bash
cd inhere
ls -la
cat "./...Hiding-From-You"
