---
layout: page
title: "Backup and Recovery"
permalink: /projects/backup-recovery/
---

# Backup and Recovery

**2025 to 2026 · Many clients**

## The problem

Our team has two rules: 1. Never lose data. 2. Refer to rule 1. A backup only matters if it runs and can be restored, and every client has a different setup.

## What I did

- **Fixed a failing cloud backup** by shrinking the one file that was too large by 43% (about 44 GB).
- **Retired Datto** at one office.
- **Recovered a user's 2018 email** from a 35.4 GB archive inside a 2022 backup.
- **Verified backup health before a server migration:** 789 runs at a 96% success rate.
- **Ran database backups and restores** for a patient record system through the vendor's built-in admin tools.
- **Worked with whatever each client has:** Windows Server Backup to external drives, SharePoint version history and archive sites, AWS snapshots, Backblaze, IBackup and FreeFileSync.

## How I approach it

- **How do you know a backup works?** Check success rates and test restores, not just the green check mark.
- **Why throttle backups?** A big first upload can choke a small office's internet during business hours.

**Tools:** Axcient, Datto, Windows Server Backup, Backblaze, IBackup, FreeFileSync, SharePoint version history, AWS EBS snapshots

[Back to home](/)
