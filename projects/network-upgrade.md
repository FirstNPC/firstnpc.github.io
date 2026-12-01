---
layout: page
title: "Network Closet Upgrade, Healthcare Office"
permalink: /projects/network-upgrade/
---

# Network Closet Upgrade, Healthcare Office

**Aug 2025 to Jun 2026 · Healthcare office**

One of the group's healthcare offices ran on a crowded network closet with an old 48-port switch that couldn't power devices over the network cable (PoE). I cleaned up the rack power and planned the move to a UniFi PoE switch.

## What I did

- **Aug 2025:** Installed a 16-outlet rack power strip (PDU) above the UniFi gateway to power the network gear.
- **Jun 2026, planning:** Mapped the closet before the switch upgrade: 24 of 29 patch ports in use, 4 free ports on the gateway, and the old 48-port switch with no PoE. Planned to move the shelf, PDU and gateway up one rack unit to make room for the new switch.
- **Jun 2026, upgrade:** A teammate then installed the new UniFi USW Pro 24 PoE under the Dream Machine SE gateway. The office now runs on the gateway, the 24-port PoE switch and three UniFi access points, and connects to a second network cabinet on the third floor.

## Why it mattered

- **PoE (Power over Ethernet)** lets one switch power desk phones and Wi-Fi access points through the network cable, instead of a separate power adapter for every device. The old 48-port switch couldn't do that.
- **A rack power strip** replaces loose power bricks and extension cords, which makes the closet safer and easier to work in.
- **Mapping the closet first** showed what was actually in use (24 of 29 patch ports, 4 free gateway ports), so the new switch could be sized and placed from facts instead of guesses.

## Before

![Old 48-port switch with tangled cabling](/assets/2025-08-08_network-upgrade_healthcare-office-a_old-48port-switch-cabling.jpg)
*The old 48-port switch and its cabling.*

## Plan

![Annotated photo of the network closet](/assets/2026-06-19_network-upgrade_healthcare-office-a_closet-annotated.jpg)
*The closet mapped for the switch upgrade: ports in use, free gateway ports and the old switch.*

![Plan to move the shelf, PDU and gateway up one rack unit](/assets/2026_network-upgrade_healthcare-office-a_switch-plan-1u-up.jpg)
*The plan: move the shelf, PDU and gateway up one rack unit to fit the new switch.*

## After

![Rack after the upgrade with the gateway above the new PoE switch](/assets/2026-06-23_network-upgrade_healthcare-office-a_rack-after-switch-upgrade.jpg)
*Jun 2026: the Dream Machine SE gateway with the new USW Pro 24 PoE switch below it, installed by a teammate.*

![UniFi console listing the gateway, switch and three access points](/assets/2026_network-upgrade_healthcare-office-a_unifi-device-list.png)
*The UniFi console after the upgrade: gateway, 24-port PoE switch and three access points, all online. Names and addresses are blurred.*

![Third-floor network cabinet](/assets/2026_network-upgrade_healthcare-office-a_third-floor-cabinet.jpg)
*The third-floor network cabinet, which connects back to the main closet.*

## Aug 2025 power work

![New PDU mounted above the UniFi gateway](/assets/2025-08-08_network-upgrade_healthcare-office-a_pdu-gateway-front.jpg)
*The new 16-outlet PDU above the UniFi gateway.*

![PDU and power adapters from an angle](/assets/2025-08-08_network-upgrade_healthcare-office-a_pdu-angle.jpg)
*The PDU and power adapters.*

![UniFi gateway and patch panel](/assets/2025-08-08_network-upgrade_healthcare-office-a_gateway-patch-panel.jpg)
*The gateway and patch panel.*

![Full network rack with firewall on top](/assets/2025-08-08_network-upgrade_healthcare-office-a_rack-full-with-firewall.jpg)
*The full rack, firewall on top.*

![Full network rack with backup unit](/assets/2025-08-08_network-upgrade_healthcare-office-a_rack-full-with-backup-unit.jpg)
*The backup unit and mini PCs in the rack.*

![Firewall and access point on top of the rack](/assets/2025-08-08_network-upgrade_healthcare-office-a_rack-top-firewall-ap.jpg)
*Firewall and a spare access point on the rack top.*

**Tools:** UniFi Dream Machine SE, UniFi USW Pro 24 PoE, UniFi access points, rack PDU, patch panels

[Back to home](/)
