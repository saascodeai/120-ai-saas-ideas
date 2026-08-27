---
name: "ScopeTwo"
slug: "scopetwo"
category: "Climate, Energy & Agtech"
tags:
  - "climate"
  - "energy"
  - "agtech"
buyer:
  name: "sustainability or finance lead at a $1B+ revenue company doing business in California that falls under SB 253 and"
why_now: "CARB confirmed an August 10, 2026 deadline for SB 253 covering Scope 1 and Scope 2 emissions on fiscal-year-2025 data, set at its February 2026 board meeting"
market_signal:
  summary: "CARB SB 253 Scope 1+2 deadline set to August 10, 2026 (FY2025 data), confirmed at the February 2026 CARB board meeting"
  source: "CARB board presentation + Sullivan & Cromwell legal memo"
  date: "2026-08-10"
price_band: "$4,999/filing–$14,999/year"
canonical_url: "https://saascode.ai/genesis/scopetwo"
---

# ScopeTwo

> An emergency-deadline Scope 2 filing wizard for California SB 253-obligated companies: ingest utility bills, compute grid emission factors, and export a CARB-submittable filing with an auditor-ready log before the August 10, 2026 deadline.

[View the live Genesis record on saascode.ai](https://saascode.ai/genesis/scopetwo)

## 1. The opportunity

California's SB 253 just turned a hard, dated filing obligation onto roughly 5,000 large companies that do business in the state -- and a large share of them have no greenhouse-gas accounting infrastructure to meet it. The buyer who feels this most is not a sustainability program with a budget and a roadmap; it is a finance or sustainability lead who recently discovered the obligation, has a fixed deadline, and has no tool. The enterprise carbon-accounting vendors that surface in a search sell multi-year platforms -- the wrong shape and the wrong timeline for someone who simply needs to file by a date.

The opening is a self-serve wizard that takes the artifacts the company already has -- its utility bills -- maps each account to the right grid emission factor, computes location-based and market-based Scope 2 against the CARB schema, and exports a submittable filing with an auditor-ready calculation log. The buyer isn't being sold a sustainability program in the abstract; they're being sold "file correctly, on time, without signing an enterprise contract."

## 2. Why now

This buyer did not exist 24 months ago, and the trigger is unusually concrete.

**The deadline (the unlock).** CARB confirmed an August 10, 2026 deadline for SB 253 covering Scope 1 and Scope 2 emissions on fiscal-year-2025 data, set at its February 2026 board meeting. For the first time there is a dated, enforceable filing obligation against a defined, enumerable set of companies -- the regulation, not a market trend, is what creates the demand. (Source: CARB board presentation + Sullivan & Cromwell legal memo -- confirmed.)

**The regulation is freshly finalized.** Because the regs were only just approved, the obligation, the deadline, and the buyer's panic are all new -- which is precisely why no self-serve product was built for this before. (Source: Sullivan & Cromwell, March 2026 -- confirmed.)

**The inputs are now cheap and public.** Grid emission factors -- the data the calculation depends on -- are available at low or no cost: eGRID 2024 is free via the EPA, and WattTime offers a free tier for monthly averages. The computation that would once have required a paid data relationship is now within reach of a small product. (Source: EPA eGRID + WattTime -- confirmed.)

The window is the whole point: the deadline is fixed, and the obligated companies will be actively looking for a way to file as the date approaches. But the window also cuts the other way -- see section 6 -- because it closes hard on August 10.

## 3. How it's solved today

Right now an obligated company that lacks tooling has three bad options. It can try to assemble the filing by hand -- pulling utility bills across PG&E, SCE, SDG&E and the community-choice aggregators, looking up the right grid factors, and computing both location-based and market-based Scope 2 against an unfamiliar CARB schema in a spreadsheet, with no calculation log an auditor would accept. It can hire a consultant for a one-off engagement priced for the deadline. Or it can start an enterprise carbon-accounting platform procurement -- a multi-year contract and an implementation that does not fit a single filing on a fixed date. Dcycle and SINAI both offer reporting platforms, but at enterprise-contract scale, not one-deadline pricing. This is the manual reality the product replaces, and it is why the pain is acute and time-boxed rather than hypothetical.

## 4. The differential angle

The non-obvious insight: **the durable asset isn't the wizard -- it's the account-to-grid mapping that accumulates underneath it.** Mapping each Californian utility and community-choice aggregator account to the correct grid emission factor is fragmented and non-public work today; once aggregated across customers it is hard to recreate. On top of that, a filing-pattern library built across a few hundred customers becomes a de-facto reference for how SB 253 filings are structured and how auditors reason about them. The compounding value is in the data the product collects while doing the obvious job, not in the obvious job itself.

The enterprise incumbents structurally can't follow into this slice in time: Persefoni is confirmed enterprise-tier with a live SB 253 module, and carbon-accounting platforms priced for multi-year contracts cannot retool to a self-serve price point before the deadline window closes. The companies that lack tooling and just need to file are too small and too time-pressed for that motion -- which is exactly the wedge.

## 5. Who pays, and why

The buyer is the sustainability or finance lead at a $1B+ revenue company doing business in California that falls under SB 253 and has no existing carbon-accounting infrastructure. They own the filing obligation and personally carry the risk of missing the deadline, which makes the willingness-to-pay legible: a defined, one-time cost against a regulatory consequence they cannot ignore.

Market signal: roughly 5,000 companies are obligated, and the category scan found no self-serve filing product in the $2K-$15K range -- the enterprise platforms that exist (across several established vendors) sell multi-year contracts. (Source: Persefoni SB 253 solution page + category scan -- strong.) Treat that $2K-$15K-per-filing range as a market-gap reference point, not a fixed model; your pricing is yours to set against the value you deliver and the buyer you land.

**Buyer psychology:** this is a "sell to the person staring at a deadline" buyer. They do not want a sustainability platform or a multi-year roadmap -- they want to file correctly and on time and stop worrying about an obligation they only recently learned they had. Speak to the deadline met, the filing accepted, and the audit trail that holds up -- not to carbon strategy.

## 6. Domain constraints & messy reality

This lives against a regulator and a hard date, and the realities are non-negotiable:

- **The deadline is the product, and it collapses.** The urgency that drives every sale is the August 10, 2026 date; after it passes, the panic is gone and what remains is an annual-cycle tool with unproven retention. A naive plan assumes the demand persists at the same intensity -- it does not.
- **The runway is short.** From mid-2026 there is very little time to reach "scrambling" buyers before filing day, which compresses everything -- acquisition, onboarding, and the product's own readiness -- into a narrow window.
- **Utility data is fragmented.** Bills arrive as PDFs, CSVs, and (where available) APIs across PG&E, SCE, SDG&E and the community-choice aggregators, each formatted in its own way. The happy path -- one clean format -- is not the real world.
- **The filing has to be auditor-correct, not just plausible.** A wrong or unsupported calculation has consequences for the company against a regulator. The auditor-ready calculation log is load-bearing, not a nice-to-have, and trust in the output is the whole proposition.
- **Litigation overhang.** The U.S. Chamber of Commerce moved to block SB 253 and a Ninth Circuit appeal is ongoing; enforcement is not currently stayed for Scope 1+2, but the legal posture is a live variable a serious build has to watch. (Source: Sullivan & Cromwell, March 2026 -- moderate.)

## 7. What "working" looks like

The product is succeeding when an obligated company that arrived with nothing but its utility bills can produce a CARB-submittable Scope 2 filing -- location-based and market-based, against the correct schema -- with a calculation log an auditor accepts, and meet the deadline. Concretely: the bills go in, the account-to-grid mapping and the computation happen with minimal manual correction, the filing exports clean, and the company files on time without an enterprise contract. If the output isn't something the company and its auditor can stand behind, it isn't working -- however polished the wizard looks.

## 8. Adjacent variants

The same engine -- accumulate utility-to-grid and filing-pattern intelligence underneath a deadline-driven reporting wizard -- points at neighboring markets. Adjacent directions include:
- **A full carbon-accounting product (Carbonfax)** is the natural next relationship: the same buyer, having filed once, is a candidate for ongoing accounting once the one-deadline job is done.
- **The same kill-the-spreadsheet pattern for a CBAM-equivalent obligation (Borderstack)** -- a different regulation forcing the same "compute-it-correctly-and-file" shape on a different buyer.
- **A board-deck consumer (Boardcast)** downstream of the same emissions data, turning the filing's numbers into the reporting leadership already has to present.
- **A Scope 3 sibling (Scopeweave)** for the harder upstream-emissions problem, and **an energy-monitoring upstream (Wattscribe)** that feeds the same utility data into the workflow.

The core stays -- the utility-to-grid mapping and filing-pattern data as the compounding asset; the regulation, the buyer, and the reporting scope change.

## 9. Open questions to resolve before you build

These are the decisions that turn this direction into a product. How you answer them is most of the actual work -- and they're yours.

- **The deadline-to-retention bet.** The honest risk is that this is a single-deadline product. Decide deliberately whether you are building a one-cycle play, an annual-cycle tool you expect customers to renew, or a beachhead whose real purpose is to transition customers into a full carbon-accounting product afterward. That choice shapes everything else.
- **The compressed runway.** From mid-2026 there is little time to reach scrambling buyers before filing day. How you find an enumerable but unannounced buyer list, and how fast you can get a customer from sign-up to a filed submission, are the questions that decide whether the window is reachable at all.
- **Utility-bill ingestion.** Bills arrive in PDF, CSV, and partial-API form across several utilities and community-choice aggregators. How much you trust automated parsing versus require human confirmation, and where you draw that line, is a core design decision with direct consequences for the filing's correctness.
- **The mapping and data layer.** The compounding asset is the per-utility / per-CCA account-to-grid mapping plus the emission-factor sources. Which data sources you rely on, how you keep them current, and how you capture the mapping so it accumulates into a moat are yours to source and validate.
- **Auditor-grade output.** The calculation log has to satisfy an auditor reasoning about an SB 253 filing. What that log must contain, how you represent location-based versus market-based Scope 2, and how you make the output defensible are decisions with real weight -- design them early.
- **Where you start.** Which utilities, which customer profile, and which slice of the obligated list give you the cleanest path to a first filed submission? Pick the slice with the most acute pain and the cleanest data, and decide how you expand from there.

## 10. How to use this with your AI

This is a direction brief, not a build spec. When you take it to your AI assistant, don't let it jump straight to architecture. First have it restate the buyer and their pain in its own words -- the finance or sustainability lead staring at a fixed CARB deadline with no tool. Then work through the open questions in section 9 -- make your assumptions explicit and decide each one deliberately before any code or schema, starting with the deadline-to-retention bet, because it reframes the whole product. The value here is the opportunity and the angle; the build is yours to own, and the decisions you make against these open questions are what make it yours and not a clone.
