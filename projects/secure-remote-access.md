---
layout: page
title: "Secure Remote Access for 8 Healthcare Offices"
permalink: /projects/secure-remote-access/
---

# Secure Remote Access for 8 Healthcare Offices

**Apr 2025 to Nov 2026 · Multi-site healthcare group · Lead**

## The problem

The group relies on remote and overseas billing staff who need the patient record system, the x-ray viewer and an insurance billing website from home. The quick fixes are risky. Remote control tools like Splashtop or RustDesk take over one office PC that someone else may need. Opening an office server to the internet is one of the most common ways ransomware gets in, because attackers scan for open servers around the clock.

**Goal:** remote staff get only the apps they need, and nobody else on the internet can even see the server.

![Diagram of the remote access path from a remote biller through SASE and the office firewall to the published apps](/assets/secure-remote-access-diagram.svg)

## How it works: three layers

**1. Network: the server is invisible unless you come through an approved path**

- TSplus runs on each office's server and publishes single apps through a web portal on port 9443.
- That port is never open to the whole internet. The office firewall only accepts it from Todyl's SASE gateway addresses, or, for a few overseas billers, from one approved IP per person.
- With the Todyl agent on, a user's traffic passes through the SASE gateway, gets checked, and arrives from an approved address. Without it, the firewall silently drops the connection. The setup fails closed.

**2. Session: users only get the published apps**

- Apps are assigned to one Active Directory group per office, so adding a user is just adding them to the group.
- Published apps only: no full desktop, no file transfer to the home PC, and drives, Explorer, Task Manager and Control Panel hidden or blocked.

**3. Browser: the billing site and nothing else**

- A Group Policy with loopback processing (Merge mode) locks down Edge inside the remote session: every website is blocked except the billing site, downloads are off, PDFs open inline, and printing still works.
- InPrivate, developer tools, guest mode, sync and extensions are turned off, and the browser always opens to the billing site's login page.
- The policy is filtered to the remote access group, so staff outside that group browse normally on the same server.

## What I did

- **Led the rollout office by office** from Apr 2025, reaching all 7 offices by Mar 2026 and the group's newly acquired 8th office in Nov 2026.
- **Set and tested the source-restricted port forwards** on each office's firewall, on pfSense at some sites and UniFi at others.
- **Built a dedicated session** for an overseas biller.
- **Wrote the browser lockdown** Group Policy for two offices, built and verified in PowerShell before linking.
- **Wrote the team's runbook and knowledge base articles:** a TSplus install guide, a Todyl guide for trusting TSplus in the EDR so it isn't blocked, a per-site discovery checklist, rollback steps and a new site checklist.

A short piece of the lockdown build, with names changed:

```powershell
$g = "SITE Edge Restricted Browsing"
$k = "HKCU\Software\Policies\Microsoft\Edge"
Set-GPRegistryValue -Name $g -Key "$k\URLBlocklist" -ValueName "1" -Type String -Value "*"
Set-GPRegistryValue -Name $g -Key "$k\URLAllowlist" -ValueName "1" -Type String -Value "billing-site.example"
Set-GPRegistryValue -Name $g -Key $k -ValueName "DownloadRestrictions" -Type DWord -Value 3
Set-GPPermission -Name $g -TargetName "Authenticated Users" -TargetType Group -PermissionLevel None
Set-GPPermission -Name $g -TargetName "Remote Users" -TargetType Group -PermissionLevel GpoApply
```

## Lessons from the rollout

- **A wildcard block also blocks custom link protocols.** The billing site's image attachment feature uses its own link scheme, so it needed its own allowlist entry or image capture failed.
- **Security filtering has a catch.** User policies are read in the computer's context, so the server needs read access. On a domain controller that means Domain Controllers, not Domain Computers. Get it wrong and the policy applies to nobody, with no error.
- **Machine-level browser policy wins.** Any Edge policy set for the whole computer overrides the per-group one, so discovery checks for it first.
- **Shared exit addresses need care.** Users coming through the same SASE address can all be locked out by one person's bad password attempts, so that address is whitelisted in the brute-force protection.
- **A missing runtime looks like a bug.** Blank PDF previews in the patient record system came from a missing WebView2 runtime on the server.

## Key decisions

- **Why not Splashtop or RustDesk?** Those control one office PC. TSplus gives each user only specific apps on the server, with no desk PC tied up.
- **Why not a regular VPN?** A VPN puts the user on the whole office network. This setup exposes only a few apps.
- **What's the risk of port forwarding?** An open port gets found by automated scans within hours. Limiting it to approved addresses removes that exposure.
- **Why lock down the browser?** Billers need one site. Blocking the rest cuts phishing and data-leak risk.

**Tools:** TSplus Remote Access and Advanced Security, Todyl SASE and EDR, pfSense, UniFi, Active Directory, Group Policy (loopback processing, security filtering), Microsoft Edge policies, PowerShell

[Back to home](/)
