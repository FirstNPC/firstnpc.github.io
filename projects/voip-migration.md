---
layout: page
title: "Cloud Phone System for a Multi-Site Healthcare Group"
permalink: /projects/voip-migration/
---

# Cloud Phone System for a Multi-Site Healthcare Group

**Dec 2024 to present · Lead**

Each office had its own phone carrier, contract and aging phones, and calls kept dropping. I moved all 7 offices onto one 3CX phone system with Twilio phone lines, kept every phone number, and owned it end to end, from the carrier connection to the desk phone.

## What I did

- **Set up Twilio Elastic SIP trunks** and connected them to 3CX.
- **Connected most phones straight to 3CX** through the office router, using 3CX session border controllers (SBCs) only where a site needed one.
- **Provisioned and tested every desk phone** by hand in the 3CX web console, setting them all up at one station before swapping them onto desks.
- **Checked each office's cabling and ports** and used UniFi PoE switches to power the phones.
- **Ported numbers from several carriers** with caller ID verification (STIR/SHAKEN) and E911 addresses.
- **Fixed chronic call quality problems** by hardening DNS, tracing one-way audio with packet captures, enabling traffic shaping, and standardizing on a stable phone firmware after the newest release broke the phones.

## Result

All 7 offices are live on one centrally managed phone system and kept their numbers. The group's newly bought 8th office chose to keep its own phone provider. At one site, the switch also identified about $260 a month in savings.

## Key decisions

- **What caused the dropped calls?** At one site, unreliable DNS (the network's address lookup) broke the phones' connection to the cloud system. Hardening DNS stopped the drops.
- **Why roll back the firmware?** The newest phone firmware stopped the phones from working, so I standardized the group on an older, stable release.
- **How do you keep a number when switching?** A number port. It needs the old account's exact details, which is usually the slow part.
- **What is STIR/SHAKEN?** Caller ID verification, so outgoing calls don't show up as spam.
- **How did you avoid downtime?** Every phone was set up at one desk first, then swapped onto desks in one pass.

## Photos

![New desk phone boxes labeled by desk](/assets/2025-09-28_phone-migration_healthcare-office-c_phone-boxes-mac-labels.jpg)
*New desk phones labeled by desk before setup. Serial numbers and MAC addresses are blurred.*

![Spreadsheet guide for reviewing phone numbers](/assets/2025-09-28_phone-migration_healthcare-office-c_number-review-sheet-guide.png)
*The number review sheet: the office marked each number Yes, No or Not Sure before porting. Names and numbers are blurred.*

**Tools:** 3CX, Twilio Elastic SIP Trunking, session border controllers, Fanvil phones, UniFi

[Back to home](/)
