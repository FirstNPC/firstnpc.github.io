---
layout: page
title: "Ransomware Response, Food Manufacturer"
permalink: /projects/ransomware-response/
---

# Ransomware Response, Food Manufacturer

**Oct to Nov 2026 · Manufacturing · Supporting role, owned Microsoft 365 recovery**

## The problem

Attackers stole admin passwords, sat in the network for weeks, then locked up the company's servers and files with ransomware. Production and finance couldn't work.

## What I did

A teammate led the response. I owned the Microsoft 365 side and the fleet sweep:

- **Found when encryption really started.** The Microsoft 365 audit log showed it began hours earlier than first scoped.
- **Restored the main production file library** in SharePoint to a clean point the same day.
- **Built a read-only PowerShell scan** and ran it across the fleet through Syncro. It flagged 17 devices, including one still encrypting and two nobody had scoped, and mapped 4,581 encrypted files across four cloud libraries.
- **Revoked sessions and reset compromised credentials.**
- **Preserved evidence** for the insurer and counsel.
- **Wrote the owner a one-page action plan** in plain language.

## Key decisions

- **Why not wipe and rebuild right away?** Insurers often require notice first, and wiping destroys evidence. We isolated machines instead.
- **Why a read-only scan?** During an incident, a script that changes nothing can't make things worse, and it wrote a verdict onto each computer's record so the whole fleet could be sorted in one view.
- **What would have prevented it?** Two-factor login on remote access, an updated firewall, and fewer shared admin accounts.

**Tools:** Microsoft Purview audit log, SharePoint version restore, Syncro RMM, PowerShell, Todyl EDR, Microsoft Entra ID

[Back to home](/)
