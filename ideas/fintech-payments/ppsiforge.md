---
name: "Ppsiforge"
slug: "ppsiforge"
category: "Fintech & Payments"
tags:
  - "fintech"
  - "payments"
buyer:
  name: "compliance officer at a Permitted Payment Stablecoin Issuer - a legally enumerated entity class of roughly 200-500"
why_now: "A FinCEN and OFAC joint proposed rule, published April 20 2026, treats Permitted Payment Stablecoin Issuers as BSA financial institutions - the legal trigger that turns \"stand up an AML program\" from optional best practice into a binding"
market_signal:
  summary: "FinCEN + OFAC joint proposed rule treating PPSIs as BSA financial institutions, published April 20 2026"
  source: "JD Supra"
  date: "2026-04-20"
price_band: "$500–$5K/month"
canonical_url: "https://saascode.ai/genesis/ppsiforge"
---

# Ppsiforge

> An AML/CFT compliance program builder for the new class of GENIUS Act stablecoin issuers that generates the written program, runs the mandatory testing, and outputs FinCEN-ready attestation bundles.

[View the live Genesis record on saascode.ai](https://saascode.ai/genesis/ppsiforge)

## 1. The opportunity

The GENIUS Act created a brand-new licensed entity - the Permitted Payment Stablecoin Issuer (PPSI) - and a follow-on federal rulemaking now treats those issuers as BSA financial institutions, which means each one must stand up a full anti-money-laundering and counter-terrorist-financing program. There is no template for a class of company that did not exist a few months ago. The realistic population is a few hundred firms, all facing the same year-end obligation at once, and the only path available today is to retain a law firm that bills by the hour to draft the written program, designate a US-resident compliance officer, schedule the required testing, and assemble the documentation FinCEN expects.

The opening is a program builder that produces all of that as software: the written AML program keyed to the rule, the officer-designation and training documents, the testing on a scheduled cadence, and a signed attestation bundle pre-filled for submission. The buyer is not being sold generic compliance tooling - they are being sold the one thing a brand-new regulated entity cannot improvise and cannot afford to get wrong.

## 2. Why now

This was unbuildable until days before the market window opened, and the timing is unusually sharp.

**The rule (the unlock).** A FinCEN and OFAC joint proposed rule, published April 20 2026, treats Permitted Payment Stablecoin Issuers as BSA financial institutions - the legal trigger that turns "stand up an AML program" from optional best practice into a binding obligation for this specific entity class. (Source: JD Supra - confirmed.) The underlying statute, the GENIUS Act, was signed into law July 18 2025. (Source: JD Supra - confirmed.)

**A named, hard deadline.** The comment period on the proposed rule closes June 9 2026, and the affected issuers need programs in place by end-2026 - a concrete window rather than a vague "sometime soon." (Source: cited rulemaking signal.)

**A documented filing path.** The FinCEN BSA E-Filing system exposes a documented SAR XML schema (version 1.3) and an E-Filing portal, so the downstream submission step is a real, documented surface rather than a black box. (Source: FinCEN BSA E-Filing - confirmed.)

The window matters because it is narrow and dated: the rule was published three days before the market window opened, the buyer class is finite, and they all hit the same deadline together. An early entrant who is in market before the rule finalizes is positioned to be the default when issuers go looking - and to accumulate program-content depth before anyone else.

## 3. How it's solved today

Right now a newly licensed issuer's compliance lead retains outside counsel. The law firm drafts a written AML program from scratch, advises on designating a US-resident AML/CFT officer, helps stand up the required periodic testing, and assembles the documentation the regulator expects - all on an hourly engagement. Reference and informational sites exist for the licensing pathway, but they explain the landscape; they do not produce a program. When the rule changes - and a proposed rule will change before it is final - the work is largely redone. The knowledge lives in the law firm's billable hours, not in anything the issuer owns or can cheaply refresh. This is the manual, expensive reality any product here is replacing, and it is why the pain is concrete: every issuer in the class faces it, and the clock is the same for all of them.

## 4. The differential angle

The non-obvious insight: the durable value is not the document generation - it is the program-versioning corpus that accumulates underneath it. Every client's program is keyed to the same evolving rule, so when FinCEN issues new guidance, that change can propagate across every client at once instead of being re-litigated firm by firm. Over time the accumulated history of how the program has tracked the rule becomes an asset a one-off law-firm engagement structurally cannot match - the issuer that stays current with the least effort does not switch back to hourly billing.

Two further sources of defensibility are worth naming as where the value concentrates, not as things that come for free: a direct relationship with the federal filing system is a slow, earned integration that becomes a barrier once established; and handling the cross-chain travel-rule problem for stablecoin transfers is an unsolved, protocol-layer challenge where a working implementation is itself a moat. The screening incumbents - the established names that sell transaction-monitoring and sanctions-screening infrastructure - structurally do not follow here: they sell detection tooling to large institutions, not program-document generation to a few-hundred-firm niche that is too small for their enterprise motion. That gap is the wedge.

## 5. Who pays, and why

The buyer is the compliance officer (or the equivalent designated AML/CFT officer) at a Permitted Payment Stablecoin Issuer - a legally enumerated entity class of roughly 200-500 firms. This person personally owns the obligation, the deadline, and the cost of getting it wrong. Their current spend is an open-ended law-firm engagement, which is the willingness-to-pay reference: the value is legible because it is measured against attorney hours that the software displaces, and the buyer can see the trade plainly.

There is no observed productized market price for this yet - the competitor scan found no PPSI-specific program builder in market, so any figure would be invented. Treat the law-firm spend it replaces as the WTP anchor and set pricing against the value delivered and the buyer you land; do not anchor on a fixed model that does not yet exist in the wild.

**Buyer psychology:** this is a buyer under a regulator's deadline who cannot afford to look unprepared. They are not shopping for features - they want a defensible, auditable program in hand before the obligation binds, and they want to stop paying by the hour to re-create it every time the rule moves. Speak to defensibility, to the deadline, and to the cost of the alternative - not to technology.

## 6. Domain constraints & messy reality

This lives in a regulated space where the realities are non-negotiable:

- **The rule is proposed, not final.** The comment period closes June 9 2026, and requirements may change before they bind. A product built here has to be designed to track a moving rule, not a frozen one - the ability to re-version the program when guidance shifts is a core constraint, not a feature.
- **The buyer class is bounded.** The cited rulemaking signal puts the population at roughly 200-500 issuers. This is a finite TAM by design - the business case has to work against a few hundred firms, not a mass market, which shapes pricing, sales motion, and how much you can invest in each relationship.
- **The output carries legal weight.** This is an attestation a regulated entity files; a wrong or sloppy program has real consequences for the issuer. Generation has to be auditable and conservative, with the human officer in the loop where the document carries personal accountability.
- **The messy edges.** The issuer whose facts do not fit the template, the cross-chain transfer that the travel-rule logic has not seen, the guidance update that lands mid-cycle, the filing surface that changes its schema. A product that only handles the clean case does not survive contact with a real compliance function under audit pressure.

## 7. What "working" looks like

The product is succeeding when an issuer can stand up a defensible, regulator-ready AML/CFT program - written program, officer designation, training, scheduled testing, and a signed attestation bundle - in a fraction of the time and cost of a law-firm engagement, and keep it current as the rule evolves without re-buying the work. Concretely: a program a compliance officer is willing to put their name behind, that stays in sync when FinCEN issues new guidance, and that an auditor can trace. If the output is not something the officer trusts under audit, it is not working - however polished the interface.

## 8. Adjacent variants

The same foundation - regulatory-program intelligence that compounds underneath a document-and-attestation workflow - points at neighboring opportunities around the same buyer. Adjacent directions include:
- a neighboring market reachable through the same stablecoin-issuer relationship once trust on the compliance pain is established.
- shares the policy-DSL approach to expressing rules as structured, versionable logic, which is the same machinery this program builder runs on.
- an adjacent compliance surface that can plug into the same buyer and the same regulatory-content foundation.
- a natural joint go-to-market: a complementary product reaching an overlapping buyer at the same moment in their lifecycle.

The core stays - accumulated regulatory-program intelligence as the compounding asset; the specific workflow and the adjacent buyer change.

## 9. Open questions to resolve before you build

These are the decisions that turn this direction into a product. How you answer them is most of the actual work - and they are yours.

- **Tracking a moving rule.** The triggering rule is proposed, not final, and will shift through its comment period and beyond. How you key the generated program to the rule, how you detect and absorb changes, and how you re-version every client's program when guidance lands is the central design problem - decide it before you generate a single document.
- **The filing integration.** A direct relationship with the federal filing system is a slow, earned thing, and the submission surface (its schema, its portal) is documented but external and subject to change. How deep you integrate, how you handle schema changes, and what your fallback is when the filing path is unavailable are all yours to source and validate.
- **The travel-rule problem.** Cross-chain travel-rule handling for stablecoin transfers is genuinely unsolved at the protocol layer. How much of it you take on, where you draw the line between what you implement and what you defer, and whether it is in your v1 at all is a consequential scope decision with no settled answer to copy.
- **Human-in-the-loop boundary.** The output is an attestation with legal weight. Where automated generation ends and the designated officer's review and sign-off begins - per document, per section - is a core design decision that determines whether the buyer can actually rely on the result.
- **Where you start.** A finite class of 200-500 firms means beachhead choice matters more, not less: which issuer profile, which part of the program, and how you expand (broader program coverage? deeper filing automation? the adjacent buyers in section 8?) shapes the whole product. Pick the slice with the sharpest pain and the cleanest requirements.

## 10. How to use this with your AI

This is a direction brief, not a build spec. When you take it to your AI assistant, do not let it jump straight to architecture or schema. First have it restate the buyer and their obligation in its own words - who files this, under what deadline, and what happens if it is wrong. Then work through the open questions in section 9, making your assumptions explicit and deciding each one deliberately before any code. The value here is the opportunity and the angle; the build is yours to own, and the decisions you make against these open questions are what make it yours and not a clone.
