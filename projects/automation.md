---
layout: page
title: "Scripts and Tooling"
permalink: /projects/automation/
---

# Scripts and Tooling

**2025 to 2026 · Built across many clients**

## The problem

In a small MSP team, the same jobs come up across dozens of clients: audits before a change, fixes across a whole office, cleanup after someone leaves. Doing them by hand, one computer at a time, is slow and inconsistent.

## Syncro RMM scripts

Syncro is the remote management tool that runs scripts on client computers without anyone visiting. I built or modified about 10 Syncro scripts, plus 9 other scripts, leveraging AI to write them and testing each one before it touched a client. The main ones:

- **Compromise sweep:** checked every computer for ransomware leftovers during an attack without changing anything, and wrote a verdict onto each computer's record so the fleet could be sorted in one view.
- **Local account audit:** a read-only report of every computer's accounts and admins before a domain join.
- **DNS fix:** pushed corrected network settings to a whole office at once during a server outage.
- **Software upgrade pair:** one script stages the new version on the server, the other upgrades every workstation from it. One rollout queued about 27 workstations.
- **Config swap:** pointed every workstation's imaging software at a new server, with a backup and a check.
- **Print spooler fix:** cleared stuck print jobs across an office when a printer kept printing blank pages.
- **Mac audit (Addigy):** a Bash script that checked the secure-access agent on 54 Macs at once.
- **Crash analyzer:** a test script that read blue-screen crash files and posted the likely cause to the ticket. I shelved it because it used too much disk space on client machines.

## Microsoft 365 license cleanup toolkit (Aug to Nov 2026)

Businesses end up paying for licenses nobody uses: someone leaves but their license keeps billing, or a previous IT provider left licenses with no clear owner. Removing a license the wrong way can delete someone's email or files.

- **Designed the process:** what data to pull, how the owner decides, and one safety rule.
- **Inventory script:** pulls every paid license, who has it, and when each person last signed in.
- **Owner review workbook:** each person's monthly and yearly cost with a keep or remove choice.
- **Archive scripts:** copy departing users' OneDrive files to an archive SharePoint site first, up to 67 GB so far, before any license changes.
- **Cleanup script:** applies only what the owner approved, converting the account to a shared mailbox before removing the license.
- **Used it at three clients,** and caught a billing mismatch (1 seat purchased, 14 in use) that I escalated to Microsoft. I applied the same review to Google Workspace clients.

## Team standards

I defined the team's formats for tickets, client emails and how-to articles, and built 7 AI workflows that produce them and walk through repeat rollouts.

## Key decisions

- **How do you keep a script from breaking client machines?** Test on one computer first, run in small batches, and keep audit scripts read-only. The compromise sweep was tested on one machine and fixed for false alarms before the full run.
- **Why convert to a shared mailbox first?** A shared mailbox is free under 50 GB and keeps all the mail. Removing the license first can lose it.
- **Why shelve the crash analyzer?** The debugging tool it needs took too much disk space, and automatic crash tickets already covered the need.

**Tools:** PowerShell, Microsoft Graph PowerShell, Bash, Python, Excel, Syncro RMM, Addigy, Hudu, Claude

[Back to home](/)
