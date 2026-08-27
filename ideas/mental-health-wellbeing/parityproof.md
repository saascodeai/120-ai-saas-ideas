---
name: "Parityproof"
slug: "parityproof"
category: "Mental Health & Wellbeing"
tags:
  - "mental-health"
  - "wellbeing"
buyer:
  name: "benefits or compliance director at a self-funded group health plan, or the TPA serving many such plans"
why_now: "In June 2026 the DOL signaled that MHPAEA NQTL comparative-analysis enforcement remains active despite the 2024 final rule's litigation pause"
market_signal:
  summary: "DOL reaffirmed MHPAEA NQTL enforcement remains active despite the 2024 final-rule litigation pause; the CAA obligation to produce an analysis within 10 days of request is in force"
  source: "AGG law firm publication (the cited source, Jun 3 2026)"
  date: "2026-06-03"
price_band: "$499–$1,999/month"
canonical_url: "https://saascode.ai/genesis/parityproof"
---

# Parityproof

> A SaaS that runs the six required mental-health-parity (MHPAEA NQTL) comparative tests on a self-funded health plan, flags the gaps, and produces a DOL-audit-ready report with a signed evidence chain.

[View the live Genesis record on saascode.ai](https://saascode.ai/genesis/parityproof)

## 1. The opportunity

Every employer running a self-funded health plan carries a statutory obligation most of them dread: keep a comparative analysis proving that the plan's non-quantitative limits on mental-health and substance-use care -- prior auth, network adequacy, medical-necessity criteria, step therapy -- are no more restrictive than the limits on medical and surgical care, and hand it to the Department of Labor within ten days of a request. The penalty for getting it wrong runs to $100 a day per affected individual, and the obligation lands across more than 39,000 enumerable plans.

Today that analysis is bought, not run. A benefits or compliance director pays a consultant a five-to-six-figure fee for a point-in-time document that is stale the moment a plan document, a vendor criterion, or a network changes -- and then waits, exposed, until the next renewal or the next DOL letter. The smallest and mid-sized plans feel this worst: the same statutory exposure as a giant employer, none of the in-house benefits-counsel bench to absorb it. The opening isn't selling "compliance software" in the abstract; it's converting a worst-case audit scramble into something monitored, current, and legible against a cost they already carry.

## 2. Why now

This became buildable only very recently, and the trigger is a regulatory one. In June 2026 the DOL signaled that MHPAEA NQTL comparative-analysis enforcement remains active despite the 2024 final rule's litigation pause -- the statutory CAA obligation to produce an analysis within ten days of a request is in force regardless of where the rulemaking lands. (Source: AGG law firm publication, the cited source, Jun 3 2026 -- confirmed.) The DOL's own 2025 MHPAEA Report to Congress puts more than 39,000 group health plans on the hook and documents active insufficiency letters and noncompliance determinations. (Source: 2025 MHPAEA Report to Congress, DOL, Feb 2026 -- confirmed.)

The second half of the window is that document-analysis tooling has only lately become reliable enough to read dense plan documents and vendor criteria and line them up against the six comparative tests -- the part that previously made consulting the only viable way to deliver this. Put the two together and you get the "just changed" story: the obligation is being actively enforced now, and for the first time the analysis can be produced by software rather than only by a billed expert engagement. The window has a real edge to it -- early movers accumulate a maintained corpus of plan rules and test logic while the category is still consultant-only.

## 3. How it's solved today

Right now the benefits or compliance lead engages an outside consultant -- the only US offering found is an expert-led service, sold in service tiers with no public pricing. The consultant collects the plan documents, the vendor medical-necessity criteria, the network and utilization-management policies; reads the medical/surgical side against the an open-source implementation side; writes up the six NQTL comparative analyses by hand; and delivers a bound report. It is expensive, slow, and -- the core problem -- a snapshot. The day a vendor changes a prior-auth rule or a network shifts, the document quietly stops being true, but nobody re-runs it until the next costly engagement or the next DOL letter forces it. The knowledge of how the tests were applied lives with the consultant, not the plan. This is the manual reality a product here is replacing, and it's why the pain is recurring rather than one-time.

## 4. The differential angle

The non-obvious insight: the durable value here isn't the analysis UI -- it's that the comparative analysis is a legal artifact, so the defensible asset is the signed evidence chain plus the policy-as-code library that encodes the six tests and the maintained corpus of plan rules underneath them. A clean interface that runs a test once is easy to copy; a system that can show, on demand and under audit, exactly which rules were compared, by what logic, on what date, with an integrity-verifiable trail -- and that re-runs automatically when a plan document changes -- is far harder to displace. Every plan analyzed deepens the rule corpus; every DOL interaction sharpens what "sufficient" actually looks like in practice.

The incumbent structurally can't follow. The only existing US player is a consulting service whose entire model is the $15K-$100K engagement -- productizing this would cannibalize its own revenue, the classic consultant-to-SaaS inversion that the conflicted incumbent is disinclined to make. And the distribution wedge compounds it: a B2B2B path through brokers and TPAs, who each touch many plans, is a channel the consultants can't match on price. That combination -- a legal-artifact moat plus a distribution the incumbent can't economically reach -- is the wedge.

## 5. Who pays, and why + buyer psychology

The buyer is the benefits or compliance director at a self-funded group health plan, or the TPA serving a book of such plans. This is a person who already owns the obligation personally: when the DOL letter arrives, producing the comparative analysis on the clock is their responsibility, and the penalty exposure is on their desk. They have an existing budget line for it -- the very consultant fee a product here displaces -- so the willingness-to-pay signal is unusually legible: a recurring monitored tool measured against a five-to-six-figure one-shot engagement writes its own ROI line, especially when the tool is current year-round and the consultant's deliverable goes stale.

Observed pricing reference in the category sits around $499-$1,999/mo per plan; treat that strictly as a market reference point against the consulting alternative, not as a fixed model -- your pricing is yours to set against the value and the buyer you land (a single plan, a multi-plan employer, and a TPA reselling across a book are three different shapes). **Buyer psychology:** this buyer is not shopping for features, they are buying down audit dread and penalty risk. They want to be able to answer a DOL request calmly, with a current document, instead of scrambling and paying a rush consulting fee. Sell to that relief and to the penalty math -- defensible, current, ten-days-ready -- not to the technology.

## 6. Domain constraints & messy reality

This sits squarely in regulated territory and the constraints are non-negotiable:

- **A wrong signed report carries liability.** The whole promise is a defensible, audit-ready artifact -- so the failure mode isn't a cosmetic bug, it's an analysis that asserts parity where there isn't any. That is the single most important reason the six tests can't be treated as a fully solved automation problem on day one.
- **The six NQTL tests are judgment-heavy.** Comparative analysis is qualitative in places -- whether a limitation is "comparable and applied no more stringently" is an interpretive call, not a pure data diff. A realistic product almost certainly needs an expert in the loop for the judgment-laden steps rather than claiming end-to-end automation; where that line sits is a core design decision, not a detail.
- **Plan documents are messy and they drift.** Coverage rules, vendor criteria, and networks live across PDFs, summary plan descriptions, and vendor portals, each structured differently, and they change mid-year without notice. A product that assumes one clean format, or that treats the analysis as one-and-done, doesn't survive contact with a real plan.
- **The enforcement backdrop can shift.** The 2024 final rule is under litigation, and an adverse ruling could soften the urgency even though the underlying CAA statutory obligation persists. A product whose pitch leans entirely on rule-driven urgency, rather than on the standing statutory duty, is exposed to that swing.
- **Handling plan and coverage data responsibly is a design constraint, not an afterthought.** Sensitive benefits data, an auditable evidence trail, and integrity guarantees on the signed report shape storage, access, and audit from the first schema -- they are not retrofittable.

## 7. What "working" looks like

The product is succeeding when a benefits lead can answer a DOL request inside the ten-day window with a current, defensible comparative analysis they didn't have to scramble or pay a rush fee to produce. Concretely: the six NQTL tests run against the plan's actual documents, gaps are surfaced early enough to fix before an audit rather than discovered during one, and the analysis re-runs automatically when a plan document changes so it never silently goes stale. Success is measured in audits answered calmly and penalty exposure closed -- not in how polished the dashboard looks. If the report can't stand up under DOL scrutiny, or if it drifts out of date between engagements the way the consultant's deliverable does, it isn't working.

## 8. Adjacent variants

The same engine -- encode a regulatory test as policy-as-code, maintain the rule corpus underneath it, and produce a defensible signed artifact -- points at neighboring buyers and markets. Adjacent directions include:
- a compliance-monitoring sibling: the same continuous-monitoring-of-a-regulated-obligation shape pointed at a different rule set.
- an adjacent regulatory-documentation surface for the same kind of buyer who has to produce evidence on demand.
- an employer-benefit billing adjacency: a different pain for the same self-funded-plan / TPA relationship you've already earned.
- other benefits-compliance and documentation workflows that can plug into the same buyer trust and the same maintained plan-rule foundation.

The core stays -- a legal-artifact moat built on a maintained rule corpus; the specific obligation and the buyer sub-segment change.

## 9. Open questions to resolve before you build

These are the decisions that turn this direction into a product -- and how you answer them is most of the actual work.

- **Where automation ends and the expert begins.** The six tests are judgment-heavy. How much of each test you trust to automated analysis versus route to an expert reviewer -- and where exactly you draw that line per test and per limitation type -- is the single most consequential decision, because it defines both the liability surface and the cost structure. Decide it deliberately; don't assume full automation.
- **What "signed and audit-ready" actually requires.** The defensibility is the product. What an evidence chain has to contain to satisfy a DOL reviewer, how you guarantee its integrity, and how you version it as plan documents change is yours to research and validate against how the DOL actually evaluates sufficiency -- not something to assume.
- **The rule corpus.** The compounding asset is real but it has to be built: how you ingest and normalize plan documents, vendor criteria, and network data that arrive in inconsistent formats; how you capture the comparison logic so it's reusable; and how you keep the corpus fresh as plans drift through the year. This is your moat -- design how it accumulates.
- **Distribution model.** Direct to plans, or B2B2B through brokers and TPAs who each carry many plans? The channel changes the product shape (single-plan vs. multi-plan vs. reseller), the pricing, and how fast the corpus grows. Pick deliberately.
- **Standing duty vs. rule-driven urgency.** Because the 2024 rule is under litigation, decide how much of your positioning rests on the durable CAA statutory obligation versus the current enforcement push -- so the product survives an adverse ruling.
- **Where you start.** One plan type, one set of high-frequency NQTLs (prior auth and network adequacy are the usual sore spots) is the sane beachhead -- but which slice, and how you expand (by NQTL type? by plan size? by channel?), shapes the whole product. Pick the slice with the most pain and the cleanest, most defensible test logic.

## 10. How to use this with your AI

This is a direction brief, not a build spec. When you take it to your AI assistant, don't let it jump straight to architecture or schemas. First have it restate -- in its own words -- who the buyer is, the obligation they carry, and exactly why the consultant snapshot fails them. Then work through the open questions in section 9, making your assumptions explicit and deciding each one deliberately before any code: above all, where automation stops and an expert reviewer starts, because that decision governs the entire liability and cost shape of this product. The value here is the opportunity and the angle; the build is yours to own, and the decisions you make against these open questions are what make it yours and not a clone.
