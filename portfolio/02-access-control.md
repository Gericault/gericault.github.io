---
layout: page
title: "Access control: two failures, one principle"
permalink: /portfolio/access-control/
sitemap: false
---

# Access control: two failures, one principle

*Training scenario. The analysis and the decisions are my own.*

## The situation

Access control failures rarely look like attacks. They look like someone doing their job with the permissions they were given, and the fact that the permissions were wrong is invisible until something happens. Both of the cases below highlight this: nobody broke in, and access was still there when it should not have been.

I picked them together because separately each reads as a one-off mistake, and together they show the same principle failing in two different places — an account, and a link.

## Case one: an administrator four years after the contract ended

A payroll system produced a high-severity event: a legal administrator account accessed payroll data at a time that did not fit normal business hours. The event log gave me five facts worth noting.

| Field | Value |
|---|---|
| Event time | 10/03/23 |
| Account | Robert Taylor Jr |
| Role | Legal / Administrator |
| Source IP | 152.207.255.255 |
| Last successful login | Same timestamp as the event |

The last-login field matches the event to the second, proving the session was live. A scheduled job or service account updates last-login the same way — checking the logon type (interactive vs non-interactive) is the difference.

The account belonged to a contractor whose engagement ended in 2019. It was still enabled, still a member of the administrator group, and still able to read payroll records after he left.

A forgotten standard account is a liability; a forgotten *administrator* account is an open door with the lock removed. An attacker who obtains those credentials has all the control they need. There is no exploitation step, no privilege escalation, only the timestamp which flagged the alert differentiates this from the contractor logging in legitimately — this is what makes valid-account abuse so difficult to catch.

Contractors leave with documentation, notes, browser profiles and password reuse. An old credential for an active admin account is an ideal target.

## Case two: a folder that never stopped being shared

The second case has no attacker at all.

A sales manager shared a folder of internal documents with their team during a meeting. The folder held material for an unannounced product, plus customer analytics and promotional assets. After the meeting the share stayed open, with a verbal instruction not to circulate the promotional material until it was approved.

On a call with a business partner, a member of that team meant to paste a link to the promotional assets and pasted the link to the internal folder instead. The partner, believing it had received approved marketing material, published the link on the company's social media page. The documents were now public.

The obvious failure is the paste. The security failure is that a share created for one meeting, for a named group, had no expiry and no restriction on who could follow the link. "Don't share this" is an administrative control aimed at people, not a technical one.

NIST SP 800-53 AC-6 puts this in a sentence: only the minimum access and authorisation required to complete a task should be granted. Restrict access by role, automatically revoke access after a period, keep logs of provisioned accounts and audit privileges regularly. Each one of those controls would have changed this outcome.

## The common thread

Neither incident needed a vulnerability. In both cases the access was granted correctly, for a reason that expired.

Permission needs a lifetime. A contractor's employment ends, a project closes, a meeting finishes. The fix cannot be left to human vigilance. It is making the expiry a property of the account or the link instead of a task on someone's list.

## What I recommend

**On-boarding, mover and off-boarding** events should come from the HR platform/system and be actioned the same day. Contractor accounts should have an end date in the directory at creation, so the account disables itself when the engagement does.

**Privileges temporary by default.** Time-bound elevation, with a reason recorded, converts a permanent liability into a logged event — Entra has the PIM system (P2 licence) built in for this purpose.

**Give every share an expiry and an audience.** Links should be bound to specific people or accounts, not to anyone who holds the URL, and they should end when the work does.

**Focus on the solution, not the incident.** The dormant administrator account is the finding. "How many accounts are enabled with no successful logins in ninety days?" is one of the first questions towards remediation.

## What I would do differently now

I would check the audit logs before writing a recommendation. Whether that account had MFA, whether the login came from a residential or hosting IP, and whether it had succeeded before are all questions that can inform my findings. The event log told me it happened; the history would have told me whether it had happened before. This is the difference between an incident and a pattern.

I would run the population query as soon as possible. Instead of recommending "audit dormant accounts" I would present a list and a privilege breakdown — we may be able to get swift approval on the action instead of waiting for policy.

## Frameworks this touches

|                |                                                                                                                                 |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| NIST SP 800-53 | AC-6 least privilege, including time-based revocation and privileged access review                                              |
| NIST CSF 2.0   | PR.AA-05 access permissions managed and reviewed, PR.DS-05 protections against data leaks, ID.AM-02 asset and account inventory |
| MITRE ATT&CK   | T1078 valid accounts — the technique the first case enables without any tooling                                                 |
