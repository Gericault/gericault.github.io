---
layout: page
title: "Controls and compliance audit: the ticks are not the work"
permalink: /portfolio/controls-audit/
sitemap: false
---

# Controls and compliance audit: the ticks are not the work

*Training scenario. The retailer is constructed; the assessment and the recommendations are my own.*

## The situation

A small online toy retailer takes card payments, sells to EU customers as well as Australian ones, and has grown past the point where one person knows every system. The ask was an assessment against fourteen common controls, plus a compliance review across PCI DSS, GDPR and SOC 2.

The deliverable is a table of yes and no. That is the problem with it. "Do you have backups" and "are the backups restorable" both get a tick from a confident answer.

So the work is not the ticks. It is deciding what each gap means in business terms, which regime it breaches, and what order to fix things in when the retailer has one part-time IT person and no budget line for security.

## What I found

Present: firewall, antivirus, backups, physical locks, CCTV, fire detection and suppression.

Missing: least privilege, disaster recovery plans, password policies, separation of duties, an IDS, ongoing management of legacy systems, encryption, and a password management system.

| Control missing | What it actually means here |
|---|---|
| Least privilege | Every account reaches more than it needs. One stolen credential is the whole estate |
| Separation of duties | One person can both raise and approve a payment |
| Password policy and manager | Credential reuse, no rotation, shared logins nobody can revoke |
| Encryption | Card and customer data readable if a disk or a backup leaves the building |
| IDS | No detection. The first sign of compromise is a customer |
| Disaster recovery plan | Backups exist, but nobody has written down what to restore first |
| Legacy system management | Unsupported systems stay in production because nothing tracks them |

## Where the gaps cluster

Eight missing controls, one root. A retailer without least privilege, without a password policy and without an identity process fails PCI DSS access control, fails SOC 2 CC6, and cannot meet GDPR's security-of-processing obligation. Three failures from one cause.

Physical controls are the opposite pattern. Locks and CCTV are cheap, visible and easy to tick, and they address a narrow risk. They are not what an auditor is worried about, and a report that leads with them reads as a business avoiding the harder question.

## The three regimes ask different questions

**PCI DSS asks about scope.** Where does cardholder data exist, and can the business prove it is not somewhere nobody looked. The requirement that catches small retailers is the one about not storing what you do not need.

**GDPR asks about the clock.** Breach notification to the supervisory authority within 72 hours. That deadline converts incident response from a nice-to-have into something the business cannot meet without a plan and a contact list written down in advance.

**SOC 2 asks about access.** CC6 is logical access: who can get in, how access is granted, how it is removed, how it is monitored. It is not law, and it matters commercially when a customer asks for the report.

## What I recommend

**Identity first.** Least privilege, separation of duties, a password manager, joiner/mover/leaver. This is the root of most of the other findings and it costs configuration, not capital.

**Encryption, and know what is stored.** Fix the card data flow first. If the retailer stops storing card numbers, a large part of the PCI DSS scope disappears with the risk.

**A tested backup and a written 72-hour process.** GDPR makes the clock a legal deadline, not an aspiration. Both are cheap and both are what small businesses put off.

**Asset classification.** The compliance gaps cannot be closed until the retailer knows what it holds and where. Classification is the precondition for every other control on the list.

**Detection proportionate to size.** Not a SIEM. Centralised authentication logs and someone looking at them weekly.

## What I would do differently now

I would ask for the card data flow diagram before opening the checklist. PCI DSS scope is defined by where card data goes, and without that diagram the first four controls are guesses about which systems matter. The checklist tells you what to look for, the data flow tells you where.

I would write findings as condition, criteria, cause, effect, recommendation. One line each. It is rigid, and it stops the report becoming an essay while making the recommendation impossible to leave vague.

And I would put an effort estimate against each recommendation. "Implement least privilege" is a project nobody schedules. "Two hours to remove admin rights from eleven accounts" is a task someone does on Friday.

## Frameworks this touches

| | |
|---|---|
| Compliance | PCI DSS v4.0, GDPR Art. 32 security of processing, GDPR Art. 33 breach notification, SOC 2 CC6 logical access |
| NIST CSF 2.0 | GV.RM-01 risk management objectives, ID.RA-04 risk response identified, PR.DS-01 data-at-rest protection |
| Practice | Evidence over assertion, sampling, documented scope boundary, condition-criteria-cause-effect-recommendation |
