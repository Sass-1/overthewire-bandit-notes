# Bandit Level 8 -> Level 9

- **Date:** 2026-12-20
- **Connection:** `ssh bandit8@bandit.labs.overthewire.org -p 2220`

## Objective
Find the single line in `data.txt` that occurs only once.

## Approach & Troubleshooting
1. Piped `sort data.txt` into `uniq -u` because `uniq` only deduplicates adjacent identical lines.

## Key Commands
```bash
sort data.txt | uniq -u
