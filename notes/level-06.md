# Bandit Level 6 -> Level 7

- **Date:** 2026-12-19
- **Connection:** `ssh bandit6@bandit.labs.overthewire.org -p 2220`

## Objective
Locate a 33-byte file owned by user `bandit7` and group `bandit6` anywhere on the server.

## Approach & Troubleshooting
1. Searched from `/` using `-user`, `-group`, and `-size 33c`, redirecting `stderr` (`2>/dev/null`) to suppress `Permission denied` noise.
2. Read the returned path (`/var/lib/dpkg/info/bandit7.password`).

## Key Commands
```bash
find / -type f -user bandit7 -group bandit6 -size 33c 2>/dev/null
cat /var/lib/dpkg/info/bandit7.password
