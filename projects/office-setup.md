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
- **Rebuilt it as an 8-drive RAID 10 server** with a clean Windows Server 2025 install. [See the rebuild](#the-server-rebuild).
- **Built a new Active Directory domain from scratch** on that server, modeled on another site's design.
- **Moved the PCs onto the domain without disrupting staff.** I audited all 13 PCs with read-only Syncro scripts, joined 12 to the domain, and migrated each user's profile so they kept their desktop and files. Shared drives map through Group Policy.
- **Converted patient records and x-rays** to the group's systems. Staff took x-rays in the new system on day one while old images converted in the background.
- **Moved email to a native Microsoft 365 account** on a new domain, with individual accounts and MFA for HIPAA traceability.
- **Set up cloud backup, locked-down remote access and security agents** on every PC and the server.

## The server rebuild

**Sep 2026 · Lead**

Before the spare could run the new office, it needed more storage and a clean, documented build. I doubled it from 4 to 8 drives, rebuilt the array as RAID 10 and installed a fresh Windows Server 2025, so the office started from a known baseline. That server then became the new office's domain controller.

![Server rebuild at a glance: RAID 10 across four mirrored pairs of 2 TB drives for 7.275 TB usable, and the seven build steps](/assets/server-rebuild-overview.svg)

| | |
|---|---|
| **Server** | Dell PowerEdge T440, BIOS 2.28.1, iDRAC9 |
| **Storage controller** | Dell PERC H330 (no cache) |
| **Drives** | 8 x 2 TB Dell Enterprise Plus SAS 12 Gbps 7.2K (4 original, 4 added) |
| **Array** | RAID 10, 64 KB stripe, 7.275 TB usable (14.5 TB raw) |
| **Operating system** | Windows Server 2025 Standard, Desktop Experience |
| **Boot** | UEFI with Secure Boot on, installer on USB (Rufus) |

**Why RAID 10:** with 8 drives it gives fast reads and writes and survives a drive failure in each mirrored pair, which suits a server holding patient-facing business data. The tradeoff is that half the raw space is usable. The H330 has no cache, so I set Write Through and No Read Ahead explicitly instead of leaving the defaults to guess.

<details markdown="1">
<summary><strong>Step-by-step screens</strong> (41 screenshots, click any to enlarge)</summary>

**1. Boot and BIOS checks**

<div class="fnpc-shots">
<a class="fnpc-shot" href="/assets/server-rebuild-01-post-boot.jpg" target="_blank"><img src="/assets/server-rebuild-01-post-boot.jpg" alt="Power on, enter System Setup" loading="lazy"><span>Power on, enter System Setup</span></a>
<a class="fnpc-shot" href="/assets/server-rebuild-04-system-setup-menu.jpg" target="_blank"><img src="/assets/server-rebuild-04-system-setup-menu.jpg" alt="System Setup main menu" loading="lazy"><span>System Setup main menu</span></a>
<a class="fnpc-shot" href="/assets/server-rebuild-05-system-bios-settings.jpg" target="_blank"><img src="/assets/server-rebuild-05-system-bios-settings.jpg" alt="System BIOS settings" loading="lazy"><span>System BIOS settings</span></a>
<a class="fnpc-shot" href="/assets/server-rebuild-06-system-security-partial.jpg" target="_blank"><img src="/assets/server-rebuild-06-system-security-partial.jpg" alt="System Security options" loading="lazy"><span>System Security options</span></a>
<a class="fnpc-shot" href="/assets/server-rebuild-07-secure-boot-settings-partial.jpg" target="_blank"><img src="/assets/server-rebuild-07-secure-boot-settings-partial.jpg" alt="Secure Boot on, Deployed Mode" loading="lazy"><span>Secure Boot on, Deployed Mode</span></a>
<a class="fnpc-shot" href="/assets/server-rebuild-08-secure-boot-warning-partial.jpg" target="_blank"><img src="/assets/server-rebuild-08-secure-boot-warning-partial.jpg" alt="Warning: setup password recommended" loading="lazy"><span>Warning: setup password recommended</span></a>
</div>

**2. Clear the old array and prep the new disks**

<div class="fnpc-shots">
<a class="fnpc-shot" href="/assets/server-rebuild-09-device-settings.jpg" target="_blank"><img src="/assets/server-rebuild-09-device-settings.jpg" alt="Open the RAID controller" loading="lazy"><span>Open the RAID controller</span></a>
<a class="fnpc-shot" href="/assets/server-rebuild-10-perc-main-menu.jpg" target="_blank"><img src="/assets/server-rebuild-10-perc-main-menu.jpg" alt="PERC H330 main menu" loading="lazy"><span>PERC H330 main menu</span></a>
<a class="fnpc-shot" href="/assets/server-rebuild-11-perc-clear-config-select.jpg" target="_blank"><img src="/assets/server-rebuild-11-perc-clear-config-select.jpg" alt="Select Clear Configuration" loading="lazy"><span>Select Clear Configuration</span></a>
<a class="fnpc-shot" href="/assets/server-rebuild-12-perc-clear-config-confirm.jpg" target="_blank"><img src="/assets/server-rebuild-12-perc-clear-config-confirm.jpg" alt="Confirm the wipe" loading="lazy"><span>Confirm the wipe</span></a>
<a class="fnpc-shot" href="/assets/server-rebuild-13-perc-clear-config-success.jpg" target="_blank"><img src="/assets/server-rebuild-13-perc-clear-config-success.jpg" alt="Old configuration cleared" loading="lazy"><span>Old configuration cleared</span></a>
<a class="fnpc-shot" href="/assets/server-rebuild-14-perc-config-management.jpg" target="_blank"><img src="/assets/server-rebuild-14-perc-config-management.jpg" alt="Configuration Management" loading="lazy"><span>Configuration Management</span></a>
<a class="fnpc-shot" href="/assets/server-rebuild-15-perc-convert-to-raid-capable.jpg" target="_blank"><img src="/assets/server-rebuild-15-perc-convert-to-raid-capable.jpg" alt="4 new disks flagged non-RAID" loading="lazy"><span>4 new disks flagged non-RAID</span></a>
<a class="fnpc-shot" href="/assets/server-rebuild-16-perc-convert-warning.jpg" target="_blank"><img src="/assets/server-rebuild-16-perc-convert-warning.jpg" alt="Convert to RAID capable" loading="lazy"><span>Convert to RAID capable</span></a>
</div>

**3. Build the RAID 10 virtual disk**

<div class="fnpc-shots">
<a class="fnpc-shot" href="/assets/server-rebuild-18-perc-create-virtual-disk.jpg" target="_blank"><img src="/assets/server-rebuild-18-perc-create-virtual-disk.jpg" alt="Create Virtual Disk" loading="lazy"><span>Create Virtual Disk</span></a>
<a class="fnpc-shot" href="/assets/server-rebuild-19-perc-create-vd-form.jpg" target="_blank"><img src="/assets/server-rebuild-19-perc-create-vd-form.jpg" alt="The default is RAID 0" loading="lazy"><span>The default is RAID 0</span></a>
<a class="fnpc-shot" href="/assets/server-rebuild-20-perc-raid-level-dropdown.jpg" target="_blank"><img src="/assets/server-rebuild-20-perc-raid-level-dropdown.jpg" alt="Choose RAID 10" loading="lazy"><span>Choose RAID 10</span></a>
<a class="fnpc-shot" href="/assets/server-rebuild-21-perc-raid10-selected.jpg" target="_blank"><img src="/assets/server-rebuild-21-perc-raid10-selected.jpg" alt="RAID 10 selected" loading="lazy"><span>RAID 10 selected</span></a>
<a class="fnpc-shot" href="/assets/server-rebuild-22-perc-select-physical-disks.jpg" target="_blank"><img src="/assets/server-rebuild-22-perc-select-physical-disks.jpg" alt="8 disks listed, none chosen" loading="lazy"><span>8 disks listed, none chosen</span></a>
<a class="fnpc-shot" href="/assets/server-rebuild-23-perc-all-disks-checked.jpg" target="_blank"><img src="/assets/server-rebuild-23-perc-all-disks-checked.jpg" alt="All 8 checked" loading="lazy"><span>All 8 checked</span></a>
<a class="fnpc-shot" href="/assets/server-rebuild-24-perc-apply-changes-partial.jpg" target="_blank"><img src="/assets/server-rebuild-24-perc-apply-changes-partial.jpg" alt="Apply changes" loading="lazy"><span>Apply changes</span></a>
<a class="fnpc-shot" href="/assets/server-rebuild-25-perc-vd-name-size-partial.jpg" target="_blank"><img src="/assets/server-rebuild-25-perc-vd-name-size-partial.jpg" alt="Name DATA, 7.275 TB" loading="lazy"><span>Name DATA, 7.275 TB</span></a>
<a class="fnpc-shot" href="/assets/server-rebuild-26-perc-create-vd-button.jpg" target="_blank"><img src="/assets/server-rebuild-26-perc-create-vd-button.jpg" alt="Create Virtual Disk" loading="lazy"><span>Create Virtual Disk</span></a>
<a class="fnpc-shot" href="/assets/server-rebuild-27-perc-data-loss-warning.jpg" target="_blank"><img src="/assets/server-rebuild-27-perc-data-loss-warning.jpg" alt="Final warning before creating" loading="lazy"><span>Final warning before creating</span></a>
</div>

**4. Boot the installer**

<div class="fnpc-shots">
<a class="fnpc-shot" href="/assets/server-rebuild-02-boot-manager-partial.jpg" target="_blank"><img src="/assets/server-rebuild-02-boot-manager-partial.jpg" alt="Boot Manager" loading="lazy"><span>Boot Manager</span></a>
<a class="fnpc-shot" href="/assets/server-rebuild-03-uefi-boot-menu-partial.jpg" target="_blank"><img src="/assets/server-rebuild-03-uefi-boot-menu-partial.jpg" alt="Pick the USB installer from the UEFI menu" loading="lazy"><span>Pick the USB installer from the UEFI menu</span></a>
</div>

**5. Install Windows Server 2025**

<div class="fnpc-shots">
<a class="fnpc-shot" href="/assets/server-rebuild-28-win-getting-ready.jpg" target="_blank"><img src="/assets/server-rebuild-28-win-getting-ready.jpg" alt="Setup starts" loading="lazy"><span>Setup starts</span></a>
<a class="fnpc-shot" href="/assets/server-rebuild-29-win-language.jpg" target="_blank"><img src="/assets/server-rebuild-29-win-language.jpg" alt="Language" loading="lazy"><span>Language</span></a>
<a class="fnpc-shot" href="/assets/server-rebuild-30-win-keyboard.jpg" target="_blank"><img src="/assets/server-rebuild-30-win-keyboard.jpg" alt="Keyboard" loading="lazy"><span>Keyboard</span></a>
<a class="fnpc-shot" href="/assets/server-rebuild-31-win-setup-option-partial.jpg" target="_blank"><img src="/assets/server-rebuild-31-win-setup-option-partial.jpg" alt="Install Windows Server" loading="lazy"><span>Install Windows Server</span></a>
<a class="fnpc-shot" href="/assets/server-rebuild-32-win-select-image-partial.jpg" target="_blank"><img src="/assets/server-rebuild-32-win-select-image-partial.jpg" alt="Image list" loading="lazy"><span>Image list</span></a>
<a class="fnpc-shot" href="/assets/server-rebuild-33-win-select-image-desktop-partial.jpg" target="_blank"><img src="/assets/server-rebuild-33-win-select-image-desktop-partial.jpg" alt="Standard, Desktop Experience" loading="lazy"><span>Standard, Desktop Experience</span></a>
<a class="fnpc-shot" href="/assets/server-rebuild-34-win-select-location.jpg" target="_blank"><img src="/assets/server-rebuild-34-win-select-location.jpg" alt="OS on a 540 GB partition" loading="lazy"><span>OS on a 540 GB partition</span></a>
<a class="fnpc-shot" href="/assets/server-rebuild-35-win-ready-to-install.jpg" target="_blank"><img src="/assets/server-rebuild-35-win-ready-to-install.jpg" alt="Ready to install" loading="lazy"><span>Ready to install</span></a>
<a class="fnpc-shot" href="/assets/server-rebuild-36-win-installing-8pct.jpg" target="_blank"><img src="/assets/server-rebuild-36-win-installing-8pct.jpg" alt="Installing" loading="lazy"><span>Installing</span></a>
<a class="fnpc-shot" href="/assets/server-rebuild-37-win-installing-33pct.jpg" target="_blank"><img src="/assets/server-rebuild-37-win-installing-33pct.jpg" alt="Reboots a few times" loading="lazy"><span>Reboots a few times</span></a>
<a class="fnpc-shot" href="/assets/server-rebuild-38-win-customize-admin.jpg" target="_blank"><img src="/assets/server-rebuild-38-win-customize-admin.jpg" alt="Set the local Administrator password" loading="lazy"><span>Set the local Administrator password</span></a>
<a class="fnpc-shot" href="/assets/server-rebuild-39-win-diagnostic-optional.jpg" target="_blank"><img src="/assets/server-rebuild-39-win-diagnostic-optional.jpg" alt="Diagnostic data choice" loading="lazy"><span>Diagnostic data choice</span></a>
</div>

**6. Verify**

<div class="fnpc-shots">
<a class="fnpc-shot" href="/assets/server-rebuild-41-win-desktop.jpg" target="_blank"><img src="/assets/server-rebuild-41-win-desktop.jpg" alt="First sign-in" loading="lazy"><span>First sign-in</span></a>
<a class="fnpc-shot" href="/assets/server-rebuild-42-win-settings-system.jpg" target="_blank"><img src="/assets/server-rebuild-42-win-settings-system.jpg" alt="Windows Update: up to date" loading="lazy"><span>Windows Update: up to date</span></a>
<a class="fnpc-shot" href="/assets/server-rebuild-44-win-activation-partial.jpg" target="_blank"><img src="/assets/server-rebuild-44-win-activation-partial.jpg" alt="Activation state: Active" loading="lazy"><span>Activation state: Active</span></a>
</div>

</details>

**What I'd improve next** (knowing the gaps is part of the job):

- **Setup password:** the BIOS recommends one with Secure Boot on. It's the first follow-up.
- **No TPM:** the T440 reported no TPM, so BitLocker with TPM protection isn't available. Full disk encryption needs another approach.
- **License:** the build used the 180-day evaluation edition, so the licensed key still needs to be applied for production.
- **Cache:** the H330 runs writes in Write Through mode. A controller with cache would speed up write-heavy work.
- **Unallocated space:** the OS sits on a 540 GB partition, leaving about 6.7 TB unallocated for data volumes.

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

**Tools:** Windows Server, Active Directory, Group Policy, DFSR, ntdsutil, dfsrdiag, dcgpofix, dcdiag, DNS, UniFi DHCP, Dell PowerEdge T440, PERC H330 RAID 10, iDRAC9, Rufus, Windows Server 2025, Syncro RMM, ForensiT User Profile Wizard, Axcient, Microsoft 365, MigrationWiz

[Back to home](/)
