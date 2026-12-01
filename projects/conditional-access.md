---
layout: page
title: "Conditional Access Fix, Market Research Firm"
permalink: /projects/conditional-access/
---

# Conditional Access Fix, Market Research Firm

**May to Aug 2026 · Market research · Lead**

![Before: old per-user MFA and a new Conditional Access policy clashed. After: one tenant-wide policy, tested and rolled out with no lockouts](/assets/conditional-access-before-after.svg)

## The problem

At a market research firm whose clients include major national brands, staff got stuck in endless SharePoint sign-in loops and outside vendors couldn't open shared files.

Two sign-in rules were fighting each other. An older per-user MFA setting was still on for 32 accounts. A newer Conditional Access policy had been added for the firm's SASE rollout, which only allows sign-ins from approved devices coming through the SASE connection. Users could pass one check and fail the other.

## What I did

- **Found the root cause:** the legacy per-user MFA clashing with the new Conditional Access policy.
- **Built one tenant-wide policy** to replace both.
- **Tested it in report-only mode for 24 hours,** which showed a 100% success rate without blocking anyone.
- **Moved 31 accounts off per-user MFA** and onto the new policy with a script.
- **Restored guest vendor access** to shared files.

## Result

One clean sign-in rule for everyone, with no lockouts during the switch.

## Key decisions

- **What is SASE?** Think of a VPN with security built in. A VPN only gives you a private tunnel. SASE also checks who you are and which device you're on, filters threats, and controls what you can reach.
- **Why test in report-only first?** It shows exactly who would be affected without locking anyone out.
- **Is excluding guests a risk?** It's a tradeoff. Guests sign in through their own company and only see what's shared with them.

**Tools:** Microsoft Entra ID Conditional Access, report-only mode, Microsoft Graph PowerShell, SharePoint Online, Todyl SASE

[Back to home](/)
