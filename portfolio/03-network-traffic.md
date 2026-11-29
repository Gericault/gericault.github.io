---
layout: page
title: "Network traffic analysis: two timeouts, two causes"
permalink: /portfolio/network-traffic-analysis/
sitemap: false
---

# Network traffic analysis: two timeouts, two causes

*Training scenario. The captures were provided; the analysis and the decisions are my own.*

## The situation

"The website is down" is a symptom, not a finding. Four different failures produce it identically: the name does not resolve, the connection is refused, the connection is accepted and then starved, or the response never comes back.

From a browser they look the same. The capture is what separates them, and in both cases below the answer is in a detail small enough to scroll past.

## Case one: a refusal, not a timeout

Customers could not load `www.yummyrecipesforme.com`. After waiting they were shown *destination port unreachable*. The capture was taken with tcpdump while the page was requested again:

```
UDP  client -> resolver:53     no response from resolver
ICMP resolver -> client        udp port 53 unreachable
```

**The ICMP response.** A firewall that drops packets leaves silence, the client retries and gives up. ICMP port unreachable is different, something received the datagram and answered. The packet arrived, there was just nothing listening on 53.

**What that rules out.** Port 53 is DNS, so the web server was never the problem. The client never resolved the name, so no HTTP request was made. It also rules out a path failure, which times out rather than answering.

**The causes that fit**, in order of likelihood:

1. The DNS service on the resolver is stopped or crashed. This produces exactly this response from the host's own stack.
2. A firewall rule is rejecting UDP 53 rather than dropping it. Distinguishable, because a reject is usually logged.
3. The client has the wrong resolver address, common after a DHCP scope change.
4. A denial of service took the resolver out. It fits the evidence, but it is the least likely of the four, because an exhausted resolver normally stops answering rather than answering with a refusal.

Ruling these apart is three checks, not an escalation: query a second resolver, check the firewall log for the rejection, confirm the resolver address the client actually received.

## Case two: accepted, then starved

Same symptom, the sales page times out. Nothing alike underneath.

```
SYN   203.0.113.0 -> webserver:443    several hundred per millisecond
SYN-ACK returned, no ACK from source
```

**The handshake.** A TCP connection takes three packets. The client sends SYN, the server replies SYN-ACK and reserves a slot, the client sends ACK. The reservation happens at the second packet, before the server knows the client exists.

**Why the server stops serving.** A SYN flood never sends the third packet. Every packet costs a slot and none are released until a timeout expires. Several hundred per millisecond fills the accept queue faster than it drains, and once it is full the server drops new connections, including from real customers. The page does not load because the connection never completes, not because the server is busy.

**Why the source is a caveat.** In a flood of this shape the source is usually spoofed. Blocking `203.0.113.0` removes nothing and risks blocking a real customer.

## What would have prevented it

- **SYN cookies**, so the server does not allocate state until the handshake completes.
- **Rate limiting per source**, at the edge rather than at the server.
- **Upstream scrubbing**, once the volume exceeds the link.

## What both taught me

Two habits.

**Read the failure semantics.** Timeout, refused and unreachable are three different answers, and each one narrows the cause before a tool is opened. A capture showing ICMP unreachable is telling you the packet arrived; one showing nothing is telling you it did not.

**Quantify before describing.** "A large number of packets" is not a finding. Packets per second, distinct sources and the ratio of SYNs to completed handshakes are.

## What I would do differently now

I would capture in the right place. A capture from the affected workstation tells you what one client saw. A capture from a span port on the server segment tells you what everyone saw, and in the flood case that is the whole investigation. Wireshark is what I reach for at work for this, usually at my own initiative rather than as part of the service desk remit.

I would also check the cheap things first: whether the name resolves, whether the port answers, whether the problem is one user or one subnet. Two minutes of that would have saved the first case most of its time, because it was never a website problem.

## Frameworks this touches

| | |
|---|---|
| MITRE ATT&CK | T1498.001 direct network flood (SYN flood) |
| NIST CSF 2.0 | DE.CM-01 network monitoring, RS.AN-03 analysis, PR.IR-01 capacity |
| Protocols | ICMP type 3 code 3 port unreachable, TCP handshake and accept queue |
