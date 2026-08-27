---
name: "DSARdesk"
slug: "dsardesk"
category: "Project & Workflow Operations"
tags:
  - "project-management"
  - "workflow-operations"
buyer:
  name: "The compliance or privacy-operations owner at a California-registered data broker — the person personally accountable for the SB 362 / DROP obligation and the one who answers a CPPA audit. They already carry a forced compliance budget line: the $6,000/year state registration fee, plus the expectation (set by the regulation itself) of paying separately for automated compliance tooling."
why_now: "This became a real, dated problem almost overnight, because the regulation and the platform that enforces it both just arrived. **The deadline (the unlock).** California's DROP platform is confirmed live by the CPPA, and the access-at-least-every-45-days requirement is in regulations effective January 1, 2026, with an August 1, 2026 deadline for brokers to be operating against it. For the first time the obligation is not abstract guidance — there is a live state system on one side and a hard date on the other. (Source: CPPA — cppa.ca.gov/data_brokers — confirmed.) **Active enforcement.** This is not a theoretical risk the buyer can defer. The CPPA has already fined Datamasters $45,000 and S&P Global $62,600 for non-compliance in January 2026 — confirmed evidence that the regulator is enforcing, not warning. (Source: CalPrivacy / CPPA — confirmed.) **A platform that can be integrated.** The DROP system is confirmed to support both manual and automated (API) access, which is what makes a purpose-built tool feasible at all rather than a glorified inbox — a request can be pulled in and a completion can be recorded against it programmatically. (Source: CPPA — confirmed.) The window matters, and it cuts both ways. The August 1, 2026 deadline is roughly eight weeks out from this idea's discovery, which is what creates the urgency — but it is also why the demand curve is uncertain: it spikes into the deadline and may then flatten toward maintenance mode. That shape is part of the opportunity to reason about, not a footnote."
market_signal:
  summary: "California DROP platform live; access-at-least-every-45-days rule effective Jan 1, 2026; Aug 1, 2026 deadline confirmed"
  source: "CPPA (cppa.ca.gov/data_brokers)"
  date: "2026-01-01"
price_band: "$199/mo (low request volume) → $499/mo (high volume + sub-processor propagation + the cross-border module)"
canonical_url: "https://saascode.ai/genesis/dsardesk"
---

# DSARdesk

A purpose-built deletion-request workflow for California-registered data brokers: it ingests CPPA DROP platform requests, verifies the requester, fans the deletion out across internal systems and named sub-processors, and produces the tamper-evident 45-day completion record SB 362 demands.

[Read DSARdesk on SaaSCode](https://saascode.ai/genesis/dsardesk)

## The opportunity

A California-registered data broker has to honor every deletion request that lands in the state's DROP platform, push it through every internal store and every sub-processor that holds a copy, and then be able to prove — to a regulator, after the fact — that it actually happened within 45 days. Today most brokers in the long tail run that on spreadsheets and email threads, with no clean chain of evidence. The regulator is already fining for the gap, and the broker registry is a public list of exactly who is exposed.

## Why now

This became a real, dated problem almost overnight, because the regulation and the platform that enforces it both just arrived. **The deadline (the unlock).** California's DROP platform is confirmed live by the CPPA, and the access-at-least-every-45-days requirement is in regulations effective January 1, 2026, with an August 1, 2026 deadline for brokers to be operating against it. For the first time the obligation is not abstract guidance — there is a live state system on one side and a hard date on the other. (Source: CPPA — cppa.ca.gov/data_brokers — confirmed.) **Active enforcement.** This is not a theoretical risk the buyer can defer. The CPPA has already fined Datamasters $45,000 and S&P Global $62,600 for non-compliance in January 2026 — confirmed evidence that the regulator is enforcing, not warning. (Source: CalPrivacy / CPPA — confirmed.) **A platform that can be integrated.** The DROP system is confirmed to support both manual and automated (API) access, which is what makes a purpose-built tool feasible at all rather than a glorified inbox — a request can be pulled in and a completion can be recorded against it programmatically. (Source: CPPA — confirmed.) The window matters, and it cuts both ways. The August 1, 2026 deadline is roughly eight weeks out from this idea's discovery, which is what creates the urgency — but it is also why the demand curve is uncertain: it spikes into the deadline and may then flatten toward maintenance mode. That shape is part of the opportunity to reason about, not a footnote.

## Who buys

The compliance or privacy-operations owner at a California-registered data broker — the person personally accountable for the SB 362 / DROP obligation and the one who answers a CPPA audit. They already carry a forced compliance budget line: the $6,000/year state registration fee, plus the expectation (set by the regulation itself) of paying separately for automated compliance tooling.

## Product direction

A purpose-built DSAR (data-subject-deletion-request) workflow for California-registered data brokers. It ingests deletion requests from the CPPA DROP platform, runs identity verification, fans the request out across the broker's internal data systems and named sub-processors, tracks execution against active + archival storage, and produces the tamper-evident 45-day completion record the law demands. Intake → verify → route → execute → document → confirm, as one auditable pipeline.

- an enumerable, public prospect list — the California data-broker registry is exactly who must comply
- a statutory deadline (Aug 1, 2026) and live enforcement doing the urgency-selling for you
- first-mover position on the long-tail brokers too small for enterprise privacy platforms to court
- the DROP-platform integration + sub-processor propagation map as an asset later entrants have to rebuild

## Proposed price band

$199/mo (low request volume) → $499/mo (high volume + sub-processor propagation + the cross-border module)

## Market signal

California DROP platform live; access-at-least-every-45-days rule effective Jan 1, 2026; Aug 1, 2026 deadline confirmed

Source: CPPA (cppa.ca.gov/data_brokers)

Signal date: 2026-01-01

## Full page

[Explore the complete DSARdesk page on saascode.ai](https://saascode.ai/genesis/dsardesk).
