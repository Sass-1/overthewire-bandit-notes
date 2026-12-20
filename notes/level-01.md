# Bandit Level 1 -> Level 2

- **Date:** 2026-12-18
- **Connection:** `ssh bandit1@bandit.labs.overthewire.org -p 2220`

## Objective
Read the password for the next level stored in a file named `-` in the home directory.

## Approach & Troubleshooting
1. Listed the directory contents with `ls`.
2. Running `cat -` failed because `-` is conventionally interpreted as standard input / an option rather than a file path.
3. Used the relative path `./-` to force the shell and `cat` to treat it as a file (an absolute path such as `/home/bandit1/-` also works).

## Key Commands
```bash
ls -la
cat ./-
