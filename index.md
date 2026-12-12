---
layout: page
---

# Daniel Youn

Senior Systems Administrator at [Techonsite](https://techonsite.com/managed-it-services-in-los-angeles-about-us/){:target="_blank"}, supporting 40+ small and medium businesses across Microsoft 365, Entra ID, Intune, and on-prem Windows infrastructure. This site collects the projects I've led and the lab work I do to stay sharp on the fundamentals.

B.S., University of California, Irvine &nbsp;·&nbsp; [CompTIA A+](https://www.certmetrics.com/comptia/public/verification.aspx?code=W825SFV9E86PFFCY){:target="_blank"} &nbsp;·&nbsp; [CompTIA Network+](https://cp.certmetrics.com/CompTIA/en/public/verify/credential/ecca61fd74df41e591fa4d4f706fd5fc){:target="_blank"} &nbsp;·&nbsp; [CompTIA Security+](https://www.certmetrics.com/comptia/public/verification.aspx?code=QVRN3X3W3V60F7G7){:target="_blank"}

---

## Highlights

- [**Onboarded an acquired healthcare office in two months:**](/projects/office-setup/) rebuilt a spare server (saving over $15,000), built its domain from scratch, and moved computers, patient records, x-rays and email.
- [**Moved 7 healthcare offices onto one cloud phone system**](/projects/voip-migration/) (3CX and Twilio), keeping every number and fixing chronic dropped calls.
- [**Secured remote access at 8 offices:**](/projects/secure-remote-access/) staff reach only the apps they need, and servers stay hidden from the internet behind SASE.
- [**Caught a Microsoft 365 account takeover the normal logs missed**](/projects/post-compromise-remediation/) by tracing a stolen login session in the background sign-in logs.
- [**Cut a cloud server's CPU load from 41% to under 9%**](/projects/aws-server-performance/) by tracing slowdowns to exhausted AWS CPU credits.
- [**Automated fleet-wide tasks with PowerShell through Syncro RMM:**](/projects/automation/) ransomware sweeps, software rollouts and DNS repairs.

---

## Field Projects

Work from production environments across healthcare, legal, finance, manufacturing and other small businesses, with client details removed.

[Short on time? See every project at a glance](/tldr/)
{:.fnpc-button}

### Infrastructure and networking

<div class="fnpc-rows">
<div style="display:flex;gap:12px;align-items:center;margin:.75em 0"><a href="/projects/office-setup/" style="flex:none"><img src="/assets/2026_raid-rebuild_healthcare-office-b_T440-drive-bays.jpg" alt="" style="width:96px;height:72px;object-fit:cover;margin:0"></a><div><a href="/projects/office-setup/"><strong>Onboarded an acquired healthcare office</strong></a><br>Reused a spare server, built a new domain and moved 13 PCs, patient records, x-rays and email.</div></div>
<div style="display:flex;gap:12px;align-items:center;margin:.75em 0"><a href="/projects/voip-migration/" style="flex:none"><img src="/assets/2025-09-28_phone-migration_healthcare-office-c_phone-boxes-mac-labels.jpg" alt="" style="width:96px;height:72px;object-fit:cover;margin:0"></a><div><a href="/projects/voip-migration/"><strong>Cloud phone system for 7 healthcare offices</strong></a><br>One 3CX and Twilio system, every number kept, dropped calls fixed.</div></div>
<div style="display:flex;gap:12px;align-items:center;margin:.75em 0"><a href="/projects/office-move/" style="flex:none"><img src="/assets/2025-08-25_new-office_medical-office_wall-rack-after.jpg" alt="" style="width:96px;height:72px;object-fit:cover;margin:0"></a><div><a href="/projects/office-move/"><strong>Server room move and Meraki migration</strong></a><br>Planned and set up a medical practice's new server room, then installed the Cisco Meraki gear that replaced its SonicWalls.</div></div>
<div style="display:flex;gap:12px;align-items:center;margin:.75em 0"><a href="/projects/network-upgrade/" style="flex:none"><img src="/assets/2026-06-23_network-upgrade_healthcare-office-a_rack-after-switch-upgrade.jpg" alt="" style="width:96px;height:72px;object-fit:cover;margin:0"></a><div><a href="/projects/network-upgrade/"><strong>Network closet upgrade</strong></a><br>Cleaned up rack power and planned the move to a UniFi 24-port PoE switch.</div></div>
<div style="display:flex;gap:12px;align-items:center;margin:.75em 0"><a href="/projects/onsite-network-builds/" style="flex:none;width:96px;height:72px;border-radius:4px;background:#eef7ee;color:#3f8f4f;display:flex;align-items:center;justify-content:center;font-weight:700;font-size:13px;text-decoration:none">Network</a><div><a href="/projects/onsite-network-builds/"><strong>Onsite network builds and fast recoveries</strong></a><br>A rental branch, a law firm move, a dead router and a fiber cut, each back online fast.</div></div>
</div>

### Security and incident response

<div class="fnpc-rows">
<div style="display:flex;gap:12px;align-items:center;margin:.75em 0"><a href="/projects/secure-remote-access/" style="flex:none;width:96px;height:72px;border-radius:4px;background:#fbf3e6;color:#a8650f;display:flex;align-items:center;justify-content:center;font-weight:700;font-size:13px;text-decoration:none">Access</a><div><a href="/projects/secure-remote-access/"><strong>Secure remote access for 8 healthcare offices</strong></a><br>Remote billers get only their apps, and the servers stay invisible to the internet.</div></div>
<div style="display:flex;gap:12px;align-items:center;margin:.75em 0"><a href="/projects/post-compromise-remediation/" style="flex:none"><img src="/assets/post-compromise-remediation/02-interactive-signins.png" alt="" style="width:96px;height:72px;object-fit:cover;margin:0"></a><div><a href="/projects/post-compromise-remediation/"><strong>The Clean Log and the Smoking Gun</strong></a><br>Investigating an AiTM account takeover: what the logs did and did not show.</div></div>
<div style="display:flex;gap:12px;align-items:center;margin:.75em 0"><a href="/projects/ransomware-response/" style="flex:none;width:96px;height:72px;border-radius:4px;background:#fbf3e6;color:#a8650f;display:flex;align-items:center;justify-content:center;font-weight:700;font-size:13px;text-decoration:none">Incident</a><div><a href="/projects/ransomware-response/"><strong>Ransomware response, food manufacturer</strong></a><br>Traced to a firewall nobody managed; restored SharePoint and OneDrive files and swept the fleet.</div></div>
<div style="display:flex;gap:12px;align-items:center;margin:.75em 0"><a href="/projects/email-compromise/" style="flex:none;width:96px;height:72px;border-radius:4px;background:#fbf3e6;color:#a8650f;display:flex;align-items:center;justify-content:center;font-weight:700;font-size:13px;text-decoration:none">Email</a><div><a href="/projects/email-compromise/"><strong>Business email compromise investigations</strong></a><br>Proved exactly what a mailbox attacker did after a fake invoice was paid.</div></div>
<div style="display:flex;gap:12px;align-items:center;margin:.75em 0"><a href="/projects/conditional-access/" style="flex:none;width:96px;height:72px;border-radius:4px;background:#fbf3e6;color:#a8650f;display:flex;align-items:center;justify-content:center;font-weight:700;font-size:13px;text-decoration:none">Identity</a><div><a href="/projects/conditional-access/"><strong>Conditional Access fix, market research firm</strong></a><br>Ended a sign-in loop and moved 31 accounts to one clean policy with no lockouts.</div></div>
</div>

### Cloud, migration and automation

<div class="fnpc-rows">
<div style="display:flex;gap:12px;align-items:center;margin:.75em 0"><a href="/projects/aws-server-performance/" style="flex:none;width:96px;height:72px;border-radius:4px;background:#e8f1fb;color:#2f6fb5;display:flex;align-items:center;justify-content:center;font-weight:700;font-size:13px;text-decoration:none">AWS</a><div><a href="/projects/aws-server-performance/"><strong>Slow cloud server, small law firm</strong></a><br>Traced slowdowns to used-up CPU credits and cut load from about 41% to 8.5%.</div></div>
<div style="display:flex;gap:12px;align-items:center;margin:.75em 0"><a href="/projects/raid-replacement/" style="flex:none"><img src="/assets/raid-replacement/04-drive-in-caddy.jpg" alt="" style="width:96px;height:72px;object-fit:cover;margin:0"></a><div><a href="/projects/raid-replacement/"><strong>RAID storage migration with path preservation</strong></a><br>New RAID 5 array on a Dell PowerEdge T340, with a directory junction so the x-ray software never noticed.</div></div>
<div style="display:flex;gap:12px;align-items:center;margin:.75em 0"><a href="/projects/sharepoint-migration/" style="flex:none;width:96px;height:72px;border-radius:4px;background:#e8f1fb;color:#2f6fb5;display:flex;align-items:center;justify-content:center;font-weight:700;font-size:13px;text-decoration:none">SharePoint</a><div><a href="/projects/sharepoint-migration/"><strong>File server to SharePoint migrations</strong></a><br>Moved a finance office and a 3-office moving company to the cloud with short cutovers.</div></div>
<div style="display:flex;gap:12px;align-items:center;margin:.75em 0"><a href="/projects/automation/" style="flex:none;width:96px;height:72px;border-radius:4px;background:#e8f1fb;color:#2f6fb5;display:flex;align-items:center;justify-content:center;font-weight:700;font-size:13px;text-decoration:none">Scripts</a><div><a href="/projects/automation/"><strong>Scripts and tooling</strong></a><br>Syncro PowerShell scripts and a Microsoft 365 license cleanup toolkit.</div></div>
<div style="display:flex;gap:12px;align-items:center;margin:.75em 0"><a href="/projects/backup-recovery/" style="flex:none;width:96px;height:72px;border-radius:4px;background:#e8f1fb;color:#2f6fb5;display:flex;align-items:center;justify-content:center;font-weight:700;font-size:13px;text-decoration:none">Backup</a><div><a href="/projects/backup-recovery/"><strong>Backup and recovery</strong></a><br>Fixed failing backups and pulled years-old email back out of an archive.</div></div>
</div>

---

## Cisco Packet Tracer Virtual Labs

Documented Packet Tracer activities from my CCNA self-study, one per Cisco Networking Academy module. Each page includes topology, configs, troubleshooting notes, and a reflection.

- [**11.0: Network Topologies**](/cptlabs/11-network-topologies/) — Configuring and hardening a Cisco router.
- [**12.0: Cabling**](/cptlabs/12-cabling/) — Physical-layer build of a multi-segment network.
- [**13.0: Network Addressing Schemes**](/cptlabs/13-network-addressing-schemes/) — Subnetting an IPv4 network.
- [**14.0: Network Communications Protocols**](/cptlabs/14-network-communications-protocols/) — DHCP scope design on a SOHO router.
- [**15.0: Routing Network Assessment**](/cptlabs/15-routing-network-assessment/) — Hardening SSH and login access on a router and switch.
- [**16.0: Network Systems**](/cptlabs/16-network-systems/) — Planning IP addresses for a two-office network (VLSM design and implementation).
- [**17.0: Basic Network Administration**](/cptlabs/17-basic-network-administration/) — Configuring secure passwords and SSH on a router and switch.
- [**18.0: Network Monitoring**](/cptlabs/18-network-monitoring/) — Examining the ARP table on hosts, switches, and routers.
