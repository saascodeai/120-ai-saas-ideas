---
name: "Cabledger"
slug: "cabledger"
category: "Climate, Energy & Agtech"
tags:
  - "climate"
  - "energy"
  - "agtech"
buyer:
  name: "compliance or trade lead at an EU importer of CBAM-covered goods (steel, cement, aluminium, fertilizers, hydrogen)"
why_now: "The EU published a draft implementing regulation on May 13, 2026 that, for the first time, permits Article 6.2/6.4 ITMOs as evidence of carbon price paid against CBAM liability — capped at 10% of reported emissions"
market_signal:
  summary: "CBAM ITMO 10%-cap draft rule published May 13, 2026 (retroactive to Jan 1, feedback closes June 10)"
  source: "Fastmarkets / Carbon Herald / the cited source"
  date: "2026-05-13"
price_band: "€499–€4,999/month"
canonical_url: "https://saascode.ai/genesis/cabledger"
---

# Cabledger

> A CBAM certificate portfolio manager that runs the new ITMO 10%-cap as an optimization problem and generates the EU Registry XML for your annual declaration.

[View the live Genesis record on saascode.ai](https://saascode.ai/genesis/cabledger)

## 1. The opportunity

Every EU importer of steel, cement, aluminium, fertilizers, or hydrogen has to surrender CBAM certificates against the embedded emissions of what it brings across the border. That was a liability calculation a tool could already do. What just changed is the *shape* of the problem: internationally transferred mitigation outcomes (ITMOs) now count as carbon price paid — but only up to 10% of reported emissions, and only from eligible host countries. The declarant is no longer asking "what do I owe?" but "what is the cheapest legal mix of domestic credits, ITMOs, and verified supplier actuals that covers what I owe?" That is a cost-minimization problem under a regulatory cap, and the buyer feeling it most is the importer with real volume and no in-house carbon-policy team to model it.

The opening is a tool that holds each importer's CBAM position, runs the cap as a solver to minimize next-quarter certificate purchases, and produces the registry-correct declaration at year end. The buyer isn't being sold a dashboard; they're being sold euros kept off a compliance bill they cannot opt out of.

## 2. Why now

This problem did not exist eleven days before the market window opened. The EU published a draft implementing regulation on May 13, 2026 that, for the first time, permits Article 6.2/6.4 ITMOs as evidence of carbon price paid against CBAM liability — capped at 10% of reported emissions, with eligibility that depends on the host country of the mitigation outcome. The rule is retroactive to January 1, 2026, and the feedback period closes June 10. (Source: Fastmarkets, Carbon Herald, the cited source — confirmed.)

That single change converts a straight liability sum into a portfolio problem, and the window is narrow by construction: a rule this fresh means no incumbent has modeled the cap yet, and the importers carrying the most exposure will be looking for an answer the moment they realize the 10% allowance is money left on the table if unused. Whoever encodes the host-country eligibility logic first defines how it gets encoded. The caution that comes with the window: this is a *draft* implementing regulation, so the exact cap mechanics could move after the feedback close — the build has to assume the rule will be revised, not frozen.

## 3. How it's solved today

Right now an importer's CBAM position lives in a spreadsheet, and several tools already help with pieces of it. CBAMBOO tracks exposure and certificate-purchase planning; IntegrityNext offers a cost simulator; CBAMDesk generates the XSD XML and plans certificates; ImSafePass does liability calculation and XML export with live ETS pricing; Climease works the exporter side, collecting supplier data. (Source: competitor scan — confirmed.) What none of them does, as of the search date, is model the ITMO deduction at all — let alone solve the 10%-cap as an optimization across credit types. So the declarant who wants to actually use the new allowance is back to reasoning about it by hand: which host countries qualify, how much of the 10% to fill with ITMOs versus domestic credits, and whether the supplier actuals they hold are strong enough to lower the reported figure the cap is calculated against. That manual reasoning is the gap a product here replaces.

## 4. The differential angle

The non-obvious insight: the durable value here is not the XML generator or the dashboard — both of those already exist in the category. It is the **ITMO eligibility corpus plus the cap solver that sits on top of it**. Because the rule is days old, the first builder owns the encoding of which host-country mitigation outcomes qualify and under what conditions — a body of regulatory interpretation that compounds as the rule is clarified through its feedback cycle. The solver itself is mathematically non-trivial precisely because the 10% cap interacts with the choice between default emission values and verified supplier actuals: lowering the reported figure with actuals changes the absolute size of the 10% allowance, which changes the optimal mix. And because the output is a number of euros saved, every quarterly statement is a self-evident proof artifact — the kind of result that makes a buyer renew without being asked.

The shallow part of the moat, honestly stated: there is no structural reason a carbon-accounting vendor couldn't add an ITMO solver later. The edge is being first to the corpus and first to the buyers while the rule is new — not a permanent lock.

## 5. Who pays & why + buyer psychology

The buyer is the compliance or trade lead at an EU importer of CBAM-covered goods — the person who owns the quarterly certificate purchase and personally answers for the annual declaration. The population is unusually legible: the CBAM-obligated declarant set is regulation-defined and enumerable, so this is a buyer you can name and reach, not a persona you have to infer. The budget already exists — it is the certificate spend itself, a line that grows as the CBAM transition phase tightens — and the value proposition is denominated in that same currency, which is the cleanest possible ROI story.

On pricing: the research did not surface an observed market-reference figure for an ITMO-solver product specifically, so there is no honest benchmark to quote here. Price it against the certificate spend the optimizer demonstrably reduces — the savings-based artifact gives you a defensible anchor that the buyer can verify on their own statement.

**Buyer psychology:** this is a buyer who experiences CBAM as a cost they cannot escape and a rulebook they did not ask to learn. They are not shopping for carbon-management software in the abstract; they want the new allowance turned into money without having to become a carbon-policy expert to claim it. Speak to euros recovered and to a declaration they can sign with confidence — not to optimization theory.

## 6. Domain constraints & messy reality

This lives on top of a moving regulation, and the realities are non-negotiable:

- **The rule is a draft.** The May 13 text is a draft implementing regulation whose cap mechanics could shift after the June 10 feedback close. The product has to treat the eligibility rules and the 10% mechanic as versioned, revisable inputs — not constants baked into the solver.
- **Eligibility is per host country, not global.** ITMO qualification depends on where the mitigation outcome originated, and that metadata has to be tracked and kept current per outcome. A naive build that treats all ITMOs as interchangeable produces declarations that won't survive audit.
- **Default-vs-actuals interacts with the cap.** The 10% allowance is a function of reported emissions, and supplier actuals can change that reported figure. The messy edge is the importer whose supplier evidence is partial or late, where the optimal mix shifts as better data arrives mid-cycle.
- **The declaration must be registry-correct and auditor-defensible.** The EU Registry expects XSD-compliant XML, and UNFCCC's CARP registry is the mandatory destination for ITMO authorization evidence (publicly accessible). An auditor-defense memo behind the optimized number carries real legal weight, and a wrong submission has consequences for the importer.
- **A note on the discovered API signals:** the related integrations surfaced for this idea were weak and topically loose, so do not assume any specific third-party service is the path — the integration surface is yours to source and validate.

## 7. What "working" looks like

The product is succeeding when an importer can see, for the coming quarter, the cheapest legal combination of domestic credits, ITMOs, and supplier actuals that covers its CBAM liability — and trust the number enough to act on it. Concretely: the 10% allowance is filled with eligible ITMOs only where that is the cheaper option, the reported figure reflects whatever verified actuals the importer holds, the annual declaration exports as registry-valid XML on the first try, and the quarterly statement shows a euro figure saved that the buyer can reconcile against their own spend. If the optimizer can't demonstrate savings the importer couldn't have reached with a spreadsheet, it isn't working — however polished the interface.

## 8. Adjacent variants

The same foundation — a maintained corpus of regulatory eligibility logic under a cost-optimization workflow — points at neighboring opportunities around this idea:

- **The liability-calculation layer** (the work Borderstack is aimed at): where this product optimizes the portfolio, the upstream piece is computing the embedded-emissions liability itself — a natural companion to the optimizer.
- **Emissions-factor supply** (the direction Carbonfax points at): the factors that feed the calculation are their own product surface, consumed downstream by tools like this one.
- **Hourly attestation for hydrogen imports** (GridReceipt's territory): hydrogen's CBAM treatment leans on time-resolved attestation, an adjacent buyer with the same compliance posture.
- **Supplier-evidence collection** (Proofbridge's dependency): the verified-actuals input the cap solver depends on is itself a workflow — gathering and validating supplier data — that some other tool has to own well.
- **Multi-commodity registry coverage** (Certlattice's sibling angle): the registry-XML and authorization-evidence layer generalizes across more than the five CBAM goods.

The core stays — eligibility intelligence as the compounding asset under an optimization workflow; the neighboring market and the specific buyer shift.

## 9. Open questions to resolve before you build

These are the decisions that turn this direction into a product. How you answer them is most of the actual work — and they're yours.

- **The eligibility corpus.** Which host-country ITMOs qualify, under what conditions, and how you keep that encoding current as the draft rule is clarified through its feedback cycle — this is the compounding asset, and how it accumulates and stays fresh is a core design decision, not a data-entry task.
- **The solver's treatment of uncertainty.** The cap mechanics could change after June 10. How you version the rule inside the optimizer, and how you communicate to the buyer that a result is computed against a draft that may move, is a design choice with trust consequences.
- **Default-vs-actuals modeling.** The 10% allowance depends on the reported figure, which supplier actuals can change. How you model that interaction — and how much you let partial or late supplier data shift an already-presented optimal mix — is genuinely non-trivial. Decide where the line is.
- **The auditor-defense layer.** A number the importer can sign needs a defensible memo behind it. What that memo asserts, how it's generated, and what level of legal review stands behind it is a build decision with real weight — decide it early, not as a feature bolted on later.
- **Where you start.** One commodity, one importer profile, one set of host countries is the sane beachhead — but which one, and how you expand (by commodity? by host-country coverage? by adding the upstream liability calc?), shapes the whole product. Pick the slice with the most exposure and the cleanest eligibility rules.

## 10. How to use this with your AI

This is a direction brief, not a build spec. When you take it to your AI assistant, don't let it jump straight to architecture or to a solver implementation. First have it restate the buyer and their pain in its own words — the importer who wants the new allowance turned into money without becoming a carbon-policy expert. Then work through the open questions in section 9, making your assumptions explicit and deciding each one deliberately before any code or schema. The value here is the opportunity and the angle; the build is yours to own, and the decisions you make against these open questions — especially how you treat a rule that is still a draft — are what make it yours and not a clone.
