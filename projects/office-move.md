---
layout: page
title: "Server Room Move and Meraki Migration, Medical Practice"
permalink: /projects/office-move/
---

# Server Room Move and Meraki Migration, Medical Practice

**Aug to Sep 2025 · Medical practice**

A medical practice moved its network gear and server into a new server room, then moved off its two SonicWall firewalls onto Cisco Meraki.

## What I did

**Server room move (Aug 2025)**

- **Mapped the old network by hand** before the move: both SonicWall firewalls, the switches and the ports linking them.
- **Planned the move** of 3 switches, 2 SonicWall firewalls and the server into the new server room.
- **Did most of the initial physical setup** of the server room and network gear, and provisioned the network equipment.

**Meraki migration (Sep 2025)**

- **Kept the old network running during the switch.** I split the main internet line with a 5-port switch, so one side fed the existing SonicWall and the other fed the new Meraki MX95 firewall on its own connection.
- **Installed the Meraki gear:** the MX95 firewall and two Meraki switches, cabled from the firewall to the switches.
- **Brought the second switch online** with a teammate who configured the Meraki network remotely: checked power, swapped cables, tried other ports and power-cycled it until it appeared.

## Result

The practice moved fully off its two SonicWall firewalls onto the Meraki MX95 and Meraki switches.

## Key decisions

- **Why split the internet line?** So the old SonicWall network kept running while the Meraki firewall was set up on its own connection. Staff weren't cut off while the new system was being configured.
- **Why connect each switch straight to the firewall?** A teammate asked for each switch to link directly to the MX95 instead of daisy-chaining switch to switch, which avoids one switch depending on the other.
- **Why map the old network first?** The old setup had two firewalls running side by side, one for phones and one for data. Knowing which port fed what made it possible to plan the move without surprises.

## Before the move

![Old server room rack with the switches and SonicWall highlighted](/assets/2025_new-office_medical-office_old-server-room-before.jpg)
*The old server room, with the switches and SonicWall to be moved highlighted.*

![Diagram of the old network with separate voice and data firewalls](/assets/2025_new-office_medical-office_old-network-diagram.svg)
*The old network, redrawn from my onsite sketch: one SonicWall and two PoE switches for the phones, and a second SonicWall for data with the main switches, NAS, server and iDRAC.*

![Two old firewalls stacked on a shelf](/assets/2025-08-22_new-office_medical-office_old-firewalls-before.jpg)
*The two old SonicWall firewalls stacked on a shelf.*

![Empty network cabinet in the new server room](/assets/2025_new-office_medical-office_new-cabinet-empty.jpg)
*The new server room's cabinet before any gear went in.*

## The move

![Open-frame rack being assembled](/assets/2025-08-22_new-office_medical-office_new-rack-assembly.jpg)
*Assembling the new open-frame rack.*

![Finished server room with wall rack, UPS and server](/assets/2025-08-25_new-office_medical-office_server-room-after.jpg)
*The finished server room with the wall rack, UPS and server.*

![Wall rack with patched switches](/assets/2025-08-25_new-office_medical-office_wall-rack-after.jpg)
*The wall rack with patched switches and the fiber internet handoff.*

## Meraki migration

![Annotated install plan for the Meraki firewall and switches](/assets/2025_meraki-migration_medical-office_install-plan.jpg)
*The install plan: the 5-port switch splitting the internet line, the MX95 firewall on top and the two Meraki switches below.*

![Meraki MX95 firewall ports](/assets/2025_meraki-migration_medical-office_mx95-ports.jpg)
*The MX95's WAN and LAN ports, with the old SonicWall behind it.*

![Uplink between the two Meraki switches](/assets/2025_meraki-migration_medical-office_switch-uplinks.jpg)
*The uplink cabling between the two Meraki switches.*

![Rack after the Meraki install](/assets/2025_meraki-migration_medical-office_rack-after.jpg)
*After: the MX95 on top of the cabinet and the two Meraki switches at the bottom.*

**Tools:** Cisco Meraki MX95, Meraki switches, SonicWall, Netgear switches, unmanaged 5-port switch

[Back to home](/)
