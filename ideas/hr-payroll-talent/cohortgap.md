---
name: "Cohortgap"
slug: "cohortgap"
category: "HR, Payroll & Talent"
tags:
  - "hr"
  - "payroll"
  - "talent"
buyer:
  name: "HR or compliance lead at a 1,000+ employee EU enterprise"
why_now: "(Sources: the EU Pay Transparency Directive 2023/970 transposition timeline; SAP's own-module launch — vendor-confirmed.) The window is narrow in a useful way: the formats are crystallizing right now"
market_signal:
  summary: "EU Pay Transparency Directive (2023/970) transposition deadline June 2026 with mandatory 2027 reporting"
  source: "EU regulation / transposition timeline"
  date: "2026-06"
price_band: "$500–$2,500/month"
canonical_url: "https://saascode.ai/genesis/cohortgap"
---

# Cohortgap

> An EU Pay Transparency Directive compliance API and workbench for large enterprises on mid-market HR systems that turns any export into country-specific statutory gap reports and an anonymized auditor packet.

[View the live Genesis record on saascode.ai](https://saascode.ai/genesis/cohortgap)

## 1. The opportunity

The buyer is the operator accountable for this workflow at an organization outside the dominant vendor ecosystems. Today the work falls on an HR or compliance lead computing gender pay gaps by role, band and department in spreadsheets, then re-shaping the output by hand for every country they report in — and getting it wrong has legal weight. The buyer isn't being sold a dashboard; they're being handed a statutory obligation their software vendor decided not to cover.

## 2. Why now

This was unbuildable until the law itself stopped moving. The Directive's transposition deadline lands in June 2026, and member-state formats only become concrete as each country transposes — build earlier and you're building against unfinished law, with every national disclosure format still a draft. The directive sets mandatory reporting obligations that begin to bite in 2027, so the buyer's countdown is real and dated, not aspirational. And the timing has a tell: SAP shipped its own pay-transparency module just days before the deadline — confirmation that the category is live and that the incumbents are moving, while pointedly serving only their own HRIS base. (Sources: the EU Pay Transparency Directive 2023/970 transposition timeline; SAP's own-module launch — vendor-confirmed.) The window is narrow in a useful way: the formats are crystallizing right now, and whoever encodes them first accumulates a corpus before the buyers come looking.

## 3. How it's solved today

Right now the compliance or HR lead pulls headcount and compensation out of whatever HRIS they run, drops it into a spreadsheet, and computes the gap by role, band and department by hand. Then comes the part that doesn't scale: each member state wants the disclosure in its own format, so the same numbers get re-cut country by country. Salary ranges missing from job postings have to be caught manually. And because individual pay can never be exposed, the analyst is hand-rolling anonymization — small cohorts, suppressed cells, judgment calls — under the eye of an auditor who will ask how every figure was derived. The knowledge of "what each country wants" lives in a consultant's deck or one person's head. This is the manual reality any product here replaces, and it's why the pain is concrete and recurring rather than hypothetical.

## 4. The differential angle

The non-obvious insight: the durable value isn't the workbench — the research confirms the workbench layer is already crowded — it's the **27-national-format corpus plus cohort-anonymization, exposed as an embeddable API.** Two things follow from that framing. First, encoding every member state's specific statutory format, kept current as each country finalizes its rules, is precisely the engineering a generalist tool skips; paired with anonymization that produces an auditor-ready verification packet without ever surfacing an individual salary, it's a body of work that compounds. The buyer is the operator accountable for this workflow at an organization outside the dominant vendor ecosystems. That narrows the moat to where the work actually is.

## 5. Who pays, and why

The buyer is the operator accountable for this workflow at an organization outside the dominant vendor ecosystems. They personally own pay-equity reporting and personally carry the 2027 obligation, and they already spend on compliance tooling their HRIS doesn't cover. The willingness-to-pay signal is reinforced by a buyer-spec request, seen in the wild, for a deterministic compliance API — this buyer wants an answer they can defend to an auditor, not a model they have to second-guess.

**Buyer psychology:** this is a buyer reporting under a deadline with legal consequences, not shopping for features. They want certainty and defensibility — a number that holds up, a packet the auditor accepts, and the confidence that no individual's salary leaked to produce it. Sell to relief from regulatory exposure and to "this will pass audit," not to dashboards.

## 6. Domain constraints & messy reality

This lives in a regulated, multi-jurisdiction space and the realities are non-negotiable:

- **Anonymization is load-bearing, not cosmetic.** The whole point is to report a true gap without exposing any individual's pay. Small departments, single-person bands and tiny cohorts are where naive anonymization leaks — the cohort logic is a core correctness concern, not a feature toggle.
- **27 formats, finalized on 27 schedules.** Each member state wants something different, and coverage is earned country by country as each one transposes. The buyer is the operator accountable for this workflow at an organization outside the dominant vendor ecosystems. The partner relationship is also a competitive risk, and that tension is permanent, not a phase.

## 7. What "working" looks like

The buyer is the operator accountable for this workflow at an organization outside the dominant vendor ecosystems. If the report isn't audit-defensible and the formats aren't actually current with each country's law, it isn't working — however polished the workbench looks.

## 8. Adjacent variants

The same core — a maintained, multi-jurisdiction statutory-format engine with anonymized, auditor-ready output, exposed as an API — points at neighboring opportunities. The buyer is the operator accountable for this workflow at an organization outside the dominant vendor ecosystems.

The core stays — the format corpus and anonymization as the compounding asset, exposed as an embeddable surface; the specific obligation and the buyer sub-segment change.

## 9. Open questions to resolve before you build

These are the decisions that turn this direction into a product. How you answer them is most of the actual work — and they're yours.

- **Which countries first.** Twenty-seven formats finalizing on twenty-seven schedules means you can't ship them all at once. Which member states to encode first — by how many of your target customers report there, by which laws are settled, by which formats are cleanest — is a sourcing-and-prioritization decision you own.
- **Anonymization method.** Where you draw cohort thresholds, how you suppress small cells, and how you keep the gap true while protecting individuals is the correctness heart of the product. Decide the method, and decide how you'd defend it to an auditor, before any code.
- **API versus workbench, and the order.** The research says the workbench is crowded and the embeddable API is the gap — but a pure API may be a harder first sale than a workbench with an API underneath. The buyer is the operator accountable for this workflow at an organization outside the dominant vendor ecosystems. Whether to integrate openly, seek partnership, or stay vendor-neutral is a strategic call with no obvious answer.
- **The verification packet.** What a "signed, auditor-ready" artifact actually contains — what it attests, how it's signed, what an auditor will accept — has to be designed against real auditor expectations, not assumed. Validate it with someone who will sign one.

## 10. How to use this with your AI

This is a direction brief, not a build spec. When you take it to your AI assistant, don't let it jump straight to architecture or pick a stack. The buyer is the operator accountable for this workflow at an organization outside the dominant vendor ecosystems. Then work through the open questions in section 9: make your assumptions explicit and decide each one deliberately — which countries, which anonymization method, API or workbench first — before any code or schema. The value here is the opportunity and the angle; the build is yours to own, and the decisions you make against these open questions are what make it yours and not a clone.
