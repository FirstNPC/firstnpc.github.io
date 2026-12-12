---
layout: page
title: "Ransomware Response, Food Manufacturer"
permalink: /projects/ransomware-response/
---

# Ransomware Response, Food Manufacturer

**Oct to Nov 2026 · Manufacturing · Supporting role, owned Microsoft 365 recovery**

Overnight on Oct 28, ransomware encrypted a food manufacturer's 3 servers and about 4,580 files that synced up into OneDrive and SharePoint. The site had two Fortinet firewalls. The internet provider managed one, which only handled the access points and switches. The way in was the second one, which an unknown outside vendor had installed. It wasn't managed by our team or the internet provider. Nobody had its login, the provider couldn't see it, and the owner didn't know it existed. A teammate led the response. I owned the Microsoft 365 recovery and helped clean up users and devices.

![How they got in: an unmanaged second firewall led to the servers, then 6 PCs over remote desktop, then encrypted files synced into OneDrive and SharePoint](/assets/ransomware-attack-path.svg)

## What I did

- **Restored the production file library the same day.** I held the restore until the team confirmed nothing infected could still sync, then rolled the library back to before the attack. It finished at 2:53 PM.
- **Restored each affected user's OneDrive.** The admin route only opens the admin's own OneDrive, so I worked with each user on their own login and picked a restore point before their first encrypted file.
- **Matched the last unidentified encrypting computer to its user,** a shared shipping PC, so it could be isolated.
- **Built a read-only PowerShell scan** and ran it across the fleet through Syncro. It flagged 17 devices, including one still encrypting and two nobody had scoped, and mapped 4,581 encrypted files across four cloud libraries.
- **Got users back in safely.** I kept a tracker of password resets and MFA setup for the affected users, done on a clean device instead of their own PC.
- **Blocked the extortion senders.** When management got "pay us" emails, I blocked the sender domains in Microsoft Defender.
- **Suggested a stopgap firewall** while the internet provider and vendors pointed fingers. I recommended a UniFi Dream Machine Pro and checked local stock, and the owner picked one up that day.
- **Sized the PC replacements** by checking scan results against the asset list.
- **Found when encryption really started,** preserved evidence for the insurer and counsel, and wrote the owner a one-page action plan in plain language.

## Timeline

![Timeline: failed logons from Sep 18, recon Oct 8 to 14, a large file pull Oct 26, then on Oct 28 remote desktop hops, encryption from 4:02 to 4:26 AM, containment by 8:53 AM and the library restore at 2:53 PM, followed by OneDrive restores, blocked extortion emails and a leak site post](/assets/ransomware-timeline.svg)

## Screens

<div class="fnpc-shots">
<a class="fnpc-shot" href="/assets/ransomware-03-library-restore-picker.jpg" target="_blank"><img src="/assets/ransomware-03-library-restore-picker.jpg" alt="Library restore page: one tall spike on the day of the attack" loading="lazy"><span>Library restore: the attack shows as one spike</span></a>
<a class="fnpc-shot" href="/assets/ransomware-04-library-restored.jpg" target="_blank"><img src="/assets/ransomware-04-library-restored.jpg" alt="Production library restore complete" loading="lazy"><span>Production library restored</span></a>
<a class="fnpc-shot" href="/assets/ransomware-01-onedrive-restore-picker.jpg" target="_blank"><img src="/assets/ransomware-01-onedrive-restore-picker.jpg" alt="A user's OneDrive restore page: all the damage on one day" loading="lazy"><span>A user's OneDrive: all the damage on one day</span></a>
<a class="fnpc-shot" href="/assets/ransomware-02-onedrive-restored.jpg" target="_blank"><img src="/assets/ransomware-02-onedrive-restored.jpg" alt="OneDrive restore complete" loading="lazy"><span>OneDrive restored</span></a>
<a class="fnpc-shot" href="/assets/ransomware-05-extortion-sender-block.jpg" target="_blank"><img src="/assets/ransomware-05-extortion-sender-block.jpg" alt="Extortion sender domains blocked in Microsoft Defender" loading="lazy"><span>Extortion sender domains blocked</span></a>
<a class="fnpc-shot" href="/assets/ransomware-06-ransom-note-redacted.jpg" target="_blank"><img src="/assets/ransomware-06-ransom-note-redacted.jpg" alt="The ransom note with its links and keys blurred" loading="lazy"><span>The ransom note (links and keys blurred)</span></a>
</div>

## Key decisions

- **Why wait to restore?** If an infected PC could still sync, it would encrypt the restored files all over again. I asked for confirmation that the hotspot was off and the affected PCs were unplugged first.
- **Why roll back to the day before?** It left a clean margin before any attacker activity that night. The library's activity chart showed the attack as one spike, and a library restore can itself be undone if it goes too far.
- **Why have users restore their own OneDrive?** From the admin side it was file by file. The user's own "Restore your OneDrive" page undoes everything after a chosen point in one go. It only reaches back 30 days, so it had a deadline.
- **Why not wipe and rebuild right away?** Insurers often require notice first, and wiping destroys evidence. We isolated machines instead.
- **Why a read-only scan?** During an incident, a script that changes nothing can't make things worse, and it wrote a verdict onto each computer's record so the whole fleet could be sorted in one view.
- **Whose firewall was it?** Not ours. Our team never managed it and had no login for it. The internet provider at first said we managed it, but it was the second Fortinet, put in by an unknown vendor. The fix is a provider work order to retire it and move its guest, office, camera and phone networks onto the provider-managed firewall.
- **What would have prevented it?** Knowing every firewall on the network and who manages it, a different admin password on each machine, EDR tamper protection turned on, and 24/7 monitoring so open alerts get worked. Since then, tamper protection has been turned on for every client.

## Result

The production library and the affected OneDrives were restored. The unmanaged firewall is being retired, and its networks are moving to the provider-managed firewall. The attackers later posted the stolen data on their leak site, and the client is working with its insurer.

**Tools:** Microsoft Purview audit log, Fortinet firewalls (the entry point), SharePoint and OneDrive Files Restore, Microsoft Defender (block list), Microsoft Entra ID, Syncro RMM, PowerShell, Todyl EDR, UniFi Dream Machine Pro

[Back to home](/)
