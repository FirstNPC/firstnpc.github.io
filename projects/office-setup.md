---
layout: page
title: "Onboarding an Acquired Healthcare Office"
permalink: /projects/office-setup/
---

# Onboarding an Acquired Healthcare Office

**Sep 2026 to present · Lead**

A healthcare group with 7 offices bought an 8th that was set up nothing like the others. Its 13 PCs had no central logins, patient records and x-rays ran on different software from the rest of the group, and email ran on GoDaddy's resold version of Microsoft 365. I did nearly all of the work to bring it onto the group's standards in about two months.

## What I did

- **Reused a spare server instead of buying new.** A Dell PowerEdge T440 was sitting idle at another office. I researched compatible drives, installed four new ones, set them up on the Dell PERC RAID controller and confirmed Windows Server support. Total cost was $1,556 against a $16,986 quote for a new server, saving over $15,000.
- **Built a new Active Directory domain from scratch** on that server, modeled on another site's design.
- **Moved the PCs onto the domain without disrupting staff.** I audited all 13 PCs with read-only Syncro scripts, joined 12 to the domain, and migrated each user's profile so they kept their desktop and files. Shared drives map through Group Policy.
- **Converted patient records and x-rays** to the group's systems. Staff took x-rays in the new system on day one while old images converted in the background.
- **Moved email to a native Microsoft 365 account** on a new domain, with individual accounts and MFA for HIPAA traceability.
- **Set up cloud backup, locked-down remote access and security agents** on every PC and the server.

## Result

The office now works like the group's other 7: central logins, the group's patient record and x-ray systems, cloud backup, locked-down remote access, and its own Microsoft 365 account. Moving the old mailboxes over with MigrationWiz is still in progress.

## Key decisions

- **Why is a workgroup a problem?** Every PC keeps its own logins, so there are no central password rules, no way to disable a departing user in one place, and no way to push settings. That also makes HIPAA access control much harder.
- **Why migrate profiles instead of fresh logins?** Joining a domain normally gives each user a blank profile. Migrating kept everyone's desktop, files and app settings, so the switch was nearly invisible to staff.
- **Why convert patients before x-rays?** X-rays are filed by patient ID, so patients had to exist in the new system first.
- **Why individual email accounts?** HIPAA needs a record of who did what, and a shared login can't show that.
- **Why reuse an old server?** It saved over $15,000. The tradeoff was the extra work of researching compatible parts and confirming the operating system was supported.

## Photo

![Spare server drive bays, four in use and four empty](/assets/2026_raid-rebuild_healthcare-office-b_T440-drive-bays.jpg)
*The spare Dell PowerEdge T440 before the rebuild: four bays in use and four empty, with room for the new drives.*

**Tools:** Windows Server, Active Directory, Group Policy, Dell PERC RAID, Syncro RMM, ForensiT User Profile Wizard, Axcient, Microsoft 365, MigrationWiz

[Back to home](/)
