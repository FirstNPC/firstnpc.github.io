---
layout: page
title: "Slow Cloud Server, Small Law Firm"
permalink: /projects/aws-server-performance/
---

# Slow Cloud Server, Small Law Firm

**Oct to Nov 2026 · Legal services · Lead**

![What drained the AWS server credits, what changed, and server load dropping from about 41% to about 8.5%](/assets/aws-cpu-before-after.svg)

## The problem

A small legal services firm runs its whole office on one Windows server in Amazon's cloud (AWS), and staff work on it through remote desktop. It kept slowing down, and restarting it only helped for a short time. The client wanted the real cause, not more restarts.

## What I found

The server was a budget "burstable" type that only runs at full speed in short bursts, using a stored allowance of CPU credits. When the allowance runs out, Amazon caps its speed. Fifteen months of CloudWatch history showed it had run out five times. The drain came from remote sessions people had left open (two were still running a week later) and Adobe Creative Cloud running in the background, not from staff work. A restart doesn't refill the allowance, which is why restarts never fixed it.

## What I did

- **Took a snapshot of the server's main drive** before changing anything, so I could roll back.
- **Set disconnected sessions to sign out after 4 hours,** and checked that nothing else overrode the setting.
- **Removed Creative Cloud and the outdated Flash Player,** keeping Acrobat for staff.
- **Confirmed the nightly server backup** was running.
- **Found leftover servers and storage** still costing about $78 a month, plus an unused address, and started safe snapshots so they could be removed.
- **Walked the client through it in plain language,** using their own 15 months of data when they pushed back.

Earlier in the year, I also got the office back online after its remote desktop went down because the card on file with Amazon had expired.

## Result

In an early check, server load dropped from about 41% to about 8.5%, without paying for a bigger server.

## Key decisions

- **Why not just upgrade the server?** A bigger server costs more every month. Fixing what was wasting the allowance came first, then sizing from real data.
- **Why snapshot first?** If a change broke something, the drive could be rolled back in minutes.

**Tools:** AWS EC2, CloudWatch, EBS snapshots, Cost Explorer, Syncro RMM diagnostics script, Windows Server Remote Desktop

[Back to home](/)
