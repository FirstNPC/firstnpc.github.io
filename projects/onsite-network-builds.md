---
layout: page
title: "Onsite Network Builds and Fast Recoveries"
permalink: /projects/onsite-network-builds/
---

# Onsite Network Builds and Fast Recoveries

**2025 to 2026 · Rental branch, law firm, moving company, media company**

## The problem

Four small businesses, four different network problems:

- A vehicle rental branch running on five mismatched internet boxes, with guests on the staff network.
- A law firm moving into a new office.
- A moving company whose 13-year-old router died.
- A media company hit by a fiber cut.

## What I did

- **Rental branch:** replaced the five devices with a UniFi Dream Router 7 and a Wi-Fi 7 access point, with guest Wi-Fi kept separate from company systems.
- **Law firm:** brought the new office online on a UniFi gateway, PoE switch and access points within one working day.
- **Moving company:** got the office back online the same visit.
- **Media company:** moved it onto its backup internet line so it stayed online through the fiber cut.

## After the build

Once a network is up, it feeds our monitoring, so we usually hear about a problem before the client does. Zabbix alerts when a device or connection goes down, Syncro flags computers that go offline, UniFi reports offline network gear, and Axcient alerts when a backup fails.

## Key decisions

- **Why separate guest and staff Wi-Fi?** Customers on guest Wi-Fi can't see or reach company computers.
- **Why remove so much equipment?** Every extra box is another point of failure and another thing to secure.

**Tools:** UniFi gateways, PoE switches and Wi-Fi 7 access points, Netgate, Zabbix, Syncro RMM

[Back to home](/)
