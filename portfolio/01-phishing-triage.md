---
layout: page
title: "Phishing triage and escalation"
permalink: /portfolio/phishing-triage/
sitemap: false
---

# Phishing triage and escalation

*Training scenario. The triage, the analysis and the decisions are my own.*

## The situation

Most phishing is decided by the Security Analyst (Tier 1).
An incident of this type is either noise to be closed with justification, or an incident that needs to be escalated.
Getting that decision wrong is either wasted analyst time or a compromised mailbox that continues quietly forwarding emails.

The scenario presented is a mid-sized company with mail filtering in front of the tenant and a two-channel alert queue: automated detections from the mail gateway, and user reports. A report came in mid-morning from HR, who had received a job application and could not tell whether the attachment was safe.

## The ticket as it arrived

```
Ticket      INC001122
Alert       MDR - Unit42 - phishing attempt, possible download of malware
Severity    Medium
Status      Was Service Desk Now Managed Security
```

The alert text is vague, it says an email may have been opened and an attachment may have been run. It does not say whether anything executed, whether anyone else received it, or whether the sender had been seen before. 

## What I checked

**Sender.** The display name was "Def Communications", a name with no relationship to the sending domain `76tguyhh6tgftrt7tg.su`. The `.su` top-level domain does not match the claimed organisation, the local part of the address is random alphanumeric characters, and the display name is a generic job title. The subject was `Re: Infrastructure Egnieer role` — a fake reply, and misspelled.

**Message.** The email addressed HR, claiming to apply for an engineering role, apologising for sending the resume and cover as a single file, and that the file was password protected for privacy with the password supplied in the body. A legitimate applicant does not password-protect a résumé to an employer and the only reason to do it is to stop the mail gateway opening the attachment and scanning its contents. The password is in the body so that a human can open it.

**The attachment.** `bfsvc.exe` — a Windows executable, not a document, named after a real Windows component (`bfsvc` - Boot File Servicing tool). Naming malware after a system binary is common practice as it can help evade defences and observation. 

**Payload.** The file hash in the ticket — `54e6ea47eb04634d3e87fd7787e2136ccfbcc80ade34f246a12cf93bab527f6b` — returned multiple VirusTotal detections pointing to a known trojan family. This isn't proof of compromise, but it does answer the question: is this known-bad?

**What the user did.** The employee had opened the archive and run the file. That changed the question from 'is this phishing?' to 'what executed on that device?' — Security Engineer scope.

## Why it escalated rather than closed

A password-protected archive from an external sender carrying an executable is a deliberate bypass of content scanning. The intent is what separates a phishing email from bulk spam. The user had executed it, so the incident had already crossed into execution.

An escalation is most useful when the next person can act without re-reading the entire ticket. The handover contained:

- the file hash and the sender domain, including urlscan.io output.
- a mailbox search request for every recipient of that sender and subject to determine further targeting attempts
- a request to check the affected device for execution of `bfsvc.exe` from the download or temp directory
- the timestamps of delivery, open and report, so containment could be scoped

Severity stayed at medium. The scope is still limited to a single device and a single mailbox. Had the recipient been in finance, or had the mailbox search returned a dozen recipients, the same evidence would have justified higher priority.

## What would have stopped it earlier

Several controls could have prevented this:

- **Email content filtering** per [ISM-1234](https://www.cyber.gov.au/sites/default/files/2023-03/PROTECT%20-%20Malicious%20Email%20Mitigation%20Strategies%20(October%202021).pdf), including blocking or quarantining password-protected archives from external senders.
- **Application control** blocking execution from user-writable folders such as `%TEMP%` and Downloads. Essential 8 places this at maturity level one.
- **Endpoint detection** on process creation, which would have assisted triage.

## What I would do differently now

Three things, all about the ticket rather than the malware.

I would submit the hash and run the mailbox search *before* writing the analysis, so the escalation carries the population of affected users instead of a note asking someone else to find out. I would record all timestamps in UTC, because time disagreement always costs more time. And I would format the ticket for a reader who picks it up with no prior knowledge of the incident at all - what is known, what is assumed, what is still unknown, and who owns each unknown.

I now know as Tier 1 Service Desk that identifying if the user ran the attachment is the end of triage for phishing emails - while escalating I can still assist identifying the recipient population for the Security team, but after confirming execution ownership is theirs.

## Frameworks this touches

|                  |                                                                                                     |
| ---------------- | --------------------------------------------------------------------------------------------------- |
| MITRE ATT&CK     | T1566.001 spearphishing attachment, T1204.002 user execution, T1036 masquerading, T1027 obfuscation |
| NIST CSF 2.0     | DE.AE-02 analysis of events, RS.MA-01 incident triage, RS.AN-03 evidence analysis                   |
| ACSC Essential 8 | Application control at maturity level one, blocking execution from user-writable paths              |
| ISM              | ISM-1234                                                                                            |
