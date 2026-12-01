---
layout: page
title: "File Server to SharePoint Migrations"
permalink: /projects/sharepoint-migration/
---

# File Server to SharePoint Migrations

**May to Sep 2025 · Finance office and moving company**

## The problem

Two companies kept their shared files on an old in-office server. That made remote work clumsy and tied their data to aging hardware.

## What I did

**Small finance office**

- **Cleaned up file names first** with a PowerShell script I built, leveraging AI, so SharePoint wouldn't choke on them. It strips leading symbols (like the ~$ on Office temp files) and characters such as #, % and &, trims stray spaces, adds a number instead of overwriting when two names would match, and logs every file it checked or renamed to a CSV.
- **Copied most of the data ahead of time,** then ran an after-hours cutover where the final sync took about an hour.
- **Swapped the office's firewall onsite** with about 2 minutes of internet downtime.

**Moving company with three offices**

A teammate owned the plan and timeline. I did most of the hands-on work:

- **Ran SharePoint setup sessions for 22 staff.**
- **Moved scanning to scan-to-email.** The second branch's Windows Server 2008 couldn't sync with SharePoint, so I proposed a small storage device for scanning, and the client chose scan-to-email instead.
- **Worked the second branch's weekend cutover** and confirmed every user there had moved over.
- **Fixed what came up afterward,** including a moving-management app that crashed over remote desktop. Event Viewer traced it to a corrupted printer driver file, and removing it fixed the app.

## Key decisions

- **Why copy most data ahead of time?** So cutover night only moves the changes, which keeps the outage short.
- **What I'd watch for next time:** business apps with hidden dependencies, like the printer driver that broke one app.

**Tools:** SharePoint Online, OneDrive, SharePoint Migration Tool, PowerShell, Event Viewer

[Back to home](/)
