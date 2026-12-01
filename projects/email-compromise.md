---
layout: page
title: "Business Email Compromise Investigations"
permalink: /projects/email-compromise/
---

# Business Email Compromise Investigations

**2026 · Led the main case**

![Timeline of the mailbox takeover and the six findings of the investigation](/assets/bec-timeline.svg)

## The problem

A scammer got into a real employee's Microsoft 365 mailbox and sent a fake $6,650 invoice to a business partner, hiding the replies with a secret inbox rule. The partner paid it before anyone noticed.

## What I did

- **Scoped a three-week takeover:** 104 attacker sign-ins, a hidden delete rule, and exactly three fraudulent messages, proven by message trace.
- **Saved the evidence before cleanup,** since deleting a rule erases what it did.
- **Flagged a separate $10,650 fake payment request** the attacker had sent into the client's own mailbox and deleted, so the client could confirm no money went out.
- **Cleared every other account,** and blocked sign-in on 8 dormant shared mailboxes.
- **Found the root cause:** two-factor login was registered but not required.

I've run the same playbook (inbox rules, forwarding, sign-ins, message traces, audit logs) on cases at two nonprofits and an apparel company.

## How it works

- **How do attackers hide?** Inbox rules that silently delete replies, so the real user never sees the partner asking about the invoice.
- **How did you prove only one partner was targeted?** A message trace lists every email the mailbox sent. Only three were the attacker's.
- **Why didn't MFA stop it?** It was registered but not enforced, so the attacker wasn't always challenged.

## Tools for checking suspicious mail

Proofpoint, VirusTotal, urlscan.io, Browserling, VMware sandbox VMs, Microsoft and Google message header analyzers, EasyDMARC (SPF, DKIM and DMARC records) and nslookup.io.

**Tools:** Exchange Online PowerShell, Microsoft Graph PowerShell, Microsoft Purview audit and eDiscovery, Microsoft Entra ID

Related: [The Clean Log and the Smoking Gun](/projects/post-compromise-remediation/), an account takeover the normal logs missed.

[Back to home](/)
