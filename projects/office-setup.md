---
layout: page
title: "Onboarding an Acquired Healthcare Office"
permalink: /projects/office-setup/
---

# Onboarding an Acquired Healthcare Office

**Sep 2026 to present · Lead**

A healthcare group with 7 offices bought an 8th that was set up nothing like the others. Its 13 PCs had no central logins, patient records and x-rays ran on different software from the rest of the group, and email ran on GoDaddy's resold version of Microsoft 365. I did nearly all of the work to bring it onto the group's standards in about two months.

![Cost comparison: Dell quoted $16,986 for a new server; reusing a spare Dell PowerEdge T440 cost $1,556, saving over $15,000](/assets/server-cost-comparison.svg)

## What I did

- **Reused a spare server instead of buying new,** saving over $15,000 during a 2026 memory shortage that [roughly doubled server memory prices](https://www.theregister.com/2026/02/02/dram_prices_expected_to_double/){:target="_blank"}. See the comparison above.
- **Built a new Active Directory domain from scratch** on that server, modeled on another site's design.
- **Moved the PCs onto the domain without disrupting staff.** I audited all 13 PCs with read-only Syncro scripts, joined 12 to the domain, and migrated each user's profile so they kept their desktop and files. Shared drives map through Group Policy.
- **Converted patient records and x-rays** to the group's systems. Staff took x-rays in the new system on day one while old images converted in the background.
- **Moved email to a native Microsoft 365 account** on a new domain, with individual accounts and MFA for HIPAA traceability.
- **Set up cloud backup, locked-down remote access and security agents** on every PC and the server.

## The problem we hit: freeing up the spare server

**Sep 2026 · Led the same-day recovery**

Wiping the spare at its old office left that office with no working domain controller. Here's what broke and how I fixed it the same day.

![Diagram: the wiped server and the idle second server left the office with no working domain controller, then six recovery steps fixed it the same day](/assets/dc-outage-diagram.svg)

<details markdown="1">
<summary><strong>Full technical walkthrough</strong> (root cause, commands, verification, lessons)</summary>

The spare server had been one of two domain controllers at the office it came from. When it was wiped to be rebuilt for the new office, that office lost every login, its Group Policy and its mapped drives for patient images and x-rays. The x-ray software went slow, then couldn't connect.

**Root cause:** the other domain controller had never finished its first copy of SYSVOL (the shared folder that holds logon scripts and Group Policy). A domain controller without a valid SYSVOL refuses to act as one, so it had quietly sat idle while the old server did all the work. Nobody noticed until the old server was wiped without being demoted first. On top of that, DHCP was still handing every computer the wiped server's address for DNS.

**What I did, in order:**

1. **Pointed the surviving server's DNS at itself,** restarted Netlogon and re-registered its records.
2. **Removed the wiped server from Active Directory** with an `ntdsutil` metadata cleanup.
3. **Ran an authoritative SYSVOL restore:** set the `msDFSR-Enabled` and `msDFSR-Options` attributes on the surviving server's SYSVOL subscription, forced DFSR to re-read Active Directory with `dfsrdiag`, and confirmed it with DFSR events 4114 and 4602. The server started answering as a domain controller.
4. **Rebuilt SYSVOL:** recreated the missing scripts and Policies folders, brought the NETLOGON share back, and rebuilt the two default policies with `dcgpofix`.
5. **Removed four orphaned Group Policies** whose files were lost with the old server. One was enforced domain-wide and was breaking Group Policy on every computer.
6. **Cleaned up DNS and DHCP:** purged stale A, NS and SRV records across all the domain's DNS zones, including leftovers from an even older server, and removed the dead address from the UniFi DHCP settings.
7. **Fixed every workstation at once** with two Syncro scripts: one to flush DNS, renew the IP and refresh Group Policy, and one to reset computers that had DNS hard-coded to the dead server.
8. **Rebuilt the drive mapping policy,** then fixed a follow-up drive letter conflict by switching the mappings to the Replace action, which clears any old mapping and recreates it.

**Verified:** `dcdiag` passes, `nltest` finds the domain controller with the expected roles, `gpresult` shows the policies applying, and the x-ray and patient record software worked end to end on the x-ray, panoramic, doctor and manager workstations.

**Lessons from the outage:**

- Demote a domain controller properly instead of wiping it.
- Before retiring one, prove the others are healthy: `dcdiag`, `repadmin /replsummary`, `nltest /dsgetdc`, and `net share` to confirm SYSVOL and NETLOGON exist.
- Back up every Group Policy first with `Backup-GPO -All`.
- Update DHCP and any hard-coded DNS before the old server goes offline.
- Keep at least two healthy domain controllers per domain.

</details>

## Result

The office now works like the group's other 7: central logins, the group's patient record and x-ray systems, cloud backup, locked-down remote access, and its own Microsoft 365 account. Moving the old mailboxes over with MigrationWiz is still in progress.

## Key decisions

- **Why is a workgroup a problem?** Every PC keeps its own logins, so there are no central password rules, no way to disable a departing user in one place, and no way to push settings. That also makes HIPAA access control much harder.
- **Why migrate profiles instead of fresh logins?** Joining a domain normally gives each user a blank profile. Migrating kept everyone's desktop, files and app settings, so the switch was nearly invisible to staff.
- **Why convert patients before x-rays?** X-rays are filed by patient ID, so patients had to exist in the new system first.
- **Why individual email accounts?** HIPAA needs a record of who did what, and a shared login can't show that.
- **Why reuse an old server?** With memory prices pushing new servers up, it saved over $15,000. The tradeoff was the extra work of researching compatible parts and confirming the operating system was supported, plus the care needed to retire it from its old office, which the problem above showed.

## Photo

![Spare server drive bays, four in use and four empty](/assets/2026_raid-rebuild_healthcare-office-b_T440-drive-bays.jpg)
*The spare Dell PowerEdge T440 before the rebuild: four bays in use and four empty, with room for the new drives.*

**Tools:** Windows Server, Active Directory, Group Policy, DFSR, ntdsutil, dfsrdiag, dcgpofix, dcdiag, DNS, UniFi DHCP, Dell PERC RAID, Syncro RMM, ForensiT User Profile Wizard, Axcient, Microsoft 365, MigrationWiz

[Back to home](/)
