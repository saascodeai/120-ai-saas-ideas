---
name: "DSARdesk"
slug: "dsardesk"
category: "Project & Workflow Operations"
tags:
  - "project-management"
  - "workflow-operations"
buyer:
  name: "compliance or privacy-operations owner at a California-registered data broker"
why_now: "California's DROP platform is confirmed live by the CPPA, and the access-at-least-every-45-days requirement is in regulations effective January 1, 2026, with an August 1, 2026 deadline for brokers to be operating against it"
market_signal:
  summary: "California DROP platform live; access-at-least-every-45-days rule effective Jan 1, 2026; Aug 1, 2026 deadline confirmed"
  source: "CPPA (the cited source)"
  date: "2026-01-01"
price_band: "$199–$499/month"
canonical_url: "https://saascode.ai/genesis/dsardesk"
---

# DSARdesk

> A purpose-built deletion-request workflow for California-registered data brokers: it ingests CPPA DROP platform requests, verifies the requester, fans the deletion out across internal systems and named sub-processors, and produces the tamper-evident 45-day completion record SB 362 demands.

[View the live Genesis record on saascode.ai](https://saascode.ai/genesis/dsardesk)

## 1. The opportunity

Under California's Delete Act (SB 362), every registered data broker has to honor deletion requests that arrive through the state's DROP platform — and not just for its own systems, but across every sub-processor that holds a copy of the data. The obligation isn't "delete it"; it's "delete it everywhere, and be able to prove you did, within 45 days, to a regulator who is already issuing fines." The largest brokers can throw a privacy team and an enterprise platform at this. The long tail — the brokers enumerable in the hundreds on a public state registry — cannot, and they are the ones most exposed: same per-request obligation, same audit risk, none of the apparatus to absorb it. The opening is a narrow workflow that does the whole loop — intake, verify, route, execute, document, confirm — and hands the broker the one thing a deletion is worthless without: proof.

## 2. Why now

This became a real, dated problem almost overnight, because the regulation and the platform that enforces it both just arrived.

**The deadline (the unlock).** California's DROP platform is confirmed live by the CPPA, and the access-at-least-every-45-days requirement is in regulations effective January 1, 2026, with an August 1, 2026 deadline for brokers to be operating against it. For the first time the obligation is not abstract guidance — there is a live state system on one side and a hard date on the other. (Source: CPPA — the cited source — confirmed.)

**Active enforcement.** This is not a theoretical risk the buyer can defer. The CPPA has already fined Datamasters $45,000 and S&P Global $62,600 for non-compliance in January 2026 — confirmed evidence that the regulator is enforcing, not warning. (Source: CalPrivacy / CPPA — confirmed.)

**A platform that can be integrated.** The DROP system is confirmed to support both manual and automated (API) access, which is what makes a purpose-built tool feasible at all rather than a glorified inbox — a request can be pulled in and a completion can be recorded against it programmatically. (Source: CPPA — confirmed.)

The window matters, and it cuts both ways. The August 1, 2026 deadline is roughly eight weeks out from this idea's discovery, which is what creates the urgency — but it is also why the demand curve is uncertain: it spikes into the deadline and may then flatten toward maintenance mode. That shape is part of the opportunity to reason about, not a footnote.

## 3. How it's solved today

For a broker in the long tail, today's reality is manual and fragile. A deletion request surfaces in the DROP platform; someone copies it into a spreadsheet or a ticket. They try to confirm the requester is who they say they are. Then they email or message each internal system owner and each sub-processor that might hold the data, asking them to delete their copy — and then they wait, chase, and hope each one actually did it. There is rarely a clean record of which systems were touched, when, or by whom, and almost never a record built to survive a regulator asking "prove it." The knowledge of which sub-processors hold what, and what each one needs to action a deletion, lives in someone's head or a shared sheet. This is the manual workflow any product here is replacing — and it is exactly the kind of process that looks fine until an audit lands on it.

## 4. The differential angle

The non-obvious insight: **the durable value isn't the workflow — it's two assets that accumulate underneath it.** First, the pre-mapped integration into the CPPA DROP platform plus a named-sub-processor propagation registry: the unglamorous, broker-by-broker work of knowing exactly where a deletion has to fan out and how each destination takes it. That is the work nobody wants to redo. Second, and more important, the artifact at the end — the tamper-evident 45-day completion record. A deletion you cannot *prove* you executed is worthless to a broker facing a CPPA audit; the provable record is the thing the buyer is actually paying for, and it is regulation-shaped rather than a generic feature.

The honest framing on competition: the gap here is a down-market one. No lightweight purpose-built tool for small data brokers was found, and the niche is plausibly too small for enterprise privacy platforms to have prioritized — but no incumbent is actually named in this idea's context, so treat the blindspot as a hypothesis to validate, not an established moat. The wedge is the long tail of registered brokers that is too small for the big platforms to court and too specific for generic deletion-request tooling to serve well.

## 5. Who pays & why

The buyer is the compliance or privacy-operations owner at a California-registered data broker — the person personally accountable for the SB 362 / DROP obligation and the one who has to answer when the CPPA asks. They already carry a compliance budget line forced by statute: the $6,000/year state registration fee, plus the regulation's own expectation that automated compliance tooling is paid for separately on top of it. That makes the spend legible — this is not a new budget you have to create, it is an existing obligation you are making safer and cheaper to discharge.

There is no observed public price point for a tool this narrow, so resist inventing one — the reference to anchor against is the buyer's existing forced compliance spend and the cost of the alternative, which is a fine in the $45K-$62.6K range plus the staff time of doing this by hand. Your pricing is yours to set against that.

**Buyer psychology:** this is a fear-and-audit buyer, not a productivity buyer. They are not shopping for elegance — they are trying to make a specific, dated, fineable exposure go away and to be able to look a regulator in the eye and produce evidence. Sell certainty and provability: "when the CPPA asks, here is the record," not "streamline your workflow."

## 6. Domain constraints & messy reality

This sits in a regulated space and the constraints are not negotiable:

- **The proof is the product.** The 45-day completion record has to be genuinely tamper-evident, because its entire job is to hold up under audit. A record a broker (or a skeptic) can quietly alter is not a record. How you make it credibly immutable is a core design constraint, not a polish item.
- **Identity verification is a real edge, and a real cost.** You cannot fan out a deletion without reasonable confidence the requester is who they claim — and getting that wrong cuts both ways (deleting on a bad request, or refusing a legitimate one). Verification also adds a genuine per-request cost that shapes the unit economics.
- **Sub-processor fan-out is the hard part.** Coverage is earned destination-by-destination: each internal system and each named sub-processor takes deletions differently, and some won't have a clean API at all. A naive build assumes a tidy, uniform set of endpoints; the real world is a heterogeneous list, each slightly wrong in its own way.
- **The messy edges:** the sub-processor that lapses or changes how it accepts requests mid-cycle, the DROP platform request that's malformed or ambiguous, the data that lives in archival or cold storage and not just the active system, the 45-day clock running while one downstream destination goes silent. A product that only handles the happy path doesn't survive a real audit.
- **Small TAM is a design fact.** The buyer registry is enumerable in the hundreds, not thousands. That shapes everything downstream — go-to-market, pricing, how much bespoke integration work per customer is sustainable.

## 7. What "working" looks like

The product is succeeding when a broker can take a DROP-platform deletion request from intake to a verified, fully-propagated, documented completion without a spreadsheet or a chase-email in sight — and when, on the day the CPPA asks, they can produce a clean, tamper-evident record for every request showing it was actioned across every system and sub-processor inside 45 days. Concretely: no missed deadlines, no "we think we deleted it" gaps, and an audit answered with evidence rather than reconstruction. If the broker still can't *prove* a deletion happened everywhere it had to, the workflow looks tidy but isn't working.

## 8. Adjacent variants

The same spine — an auditable compliance workflow that fans an obligation out across systems and produces defensible proof — points at neighboring opportunities. Adjacent directions include:
sits in a compliance-workflow family: Compliancecore and Compliancekit are siblings in that same family, and Gatekeeper is an adjacent compliance lineage built around the EU AI Act. The pattern that travels is the auditable intake-to-proof pipeline; what changes is the regulation, the trigger, and the buyer. The natural neighbors are other deadline-shaped compliance obligations — other state privacy regimes that force a deletion-and-prove loop, or adjacent obligations on the same registered-broker buyer who already trusts you with one. The core stays — defensible, tamper-evident proof as the asset; the statute and the sub-processor map change.

## 9. Open questions to resolve before you build

These are the decisions that turn this direction into a product. How you answer them is most of the actual work — and they're yours.

- **DROP integration depth.** The platform supports both manual and automated access, but how far you lean on automated pull/record versus manual handling — and how you stay resilient when the platform is slow, changes, or returns something malformed — is yours to source and validate against the live system.
- **Identity verification.** You need defensible confidence in the requester without strangling legitimate requests. How strict to be, where to draw the line, and how to absorb the per-request cost (which third-party verification approach, or whether to verify in-house) is a core design and unit-economics decision — and any specific verification service is a choice for you to make, not a given.
- **Sub-processor fan-out and the propagation registry.** This is the unglamorous moat. How you capture which sub-processors hold what, how each one accepts a deletion, how you handle the ones with no clean integration, and how you keep that map fresh as brokers change vendors — design how this accumulates, because rebuilding it is exactly what a later entrant won't want to do. (The general shape is multi-destination workflow fan-out; which integration approach delivers it is yours to evaluate, not pre-decided.)
- **Making the record genuinely tamper-evident.** The completion record's whole value is that it holds up under audit. What "tamper-evident" concretely means in your architecture — and how a regulator or auditor would actually verify it — is a load-bearing decision to make deliberately and early.
- **Where you start, and the demand curve.** The deadline creates a spike that may flatten to maintenance mode afterward. Decide which slice of the registry to land first, and design for the real possibility that this is a sharp acquisition window followed by a retention-and-expansion game — that shapes pricing, GTM, and how much per-customer integration work is sustainable.

## 10. How to use this with your AI

This is a direction brief, not a build spec. When you take it to your AI assistant, don't let it jump straight to architecture. First have it restate the buyer and their exposure — the registered data broker staring down a fineable, dated obligation — in its own words. Then work through the open questions in section 9: make your assumptions explicit and decide each one deliberately before any code or schema. The value here is the opportunity and the angle; the build is yours to own, and the decisions you make against these open questions are what make it yours and not a clone.
