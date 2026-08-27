---
name: "Cliffwatch"
slug: "cliffwatch"
category: "Insurance & Insurtech"
tags:
  - "insurance"
  - "insurtech"
buyer:
  name: "self-employed founder or small-business owner on a marketplace (ACA) plan whose income lands near the 400% FPL"
why_now: "The window matters because the affected owners are living their first cliff year right now and discovering the exposure as they go"
market_signal:
  summary: "ACA subsidy cliff restored as of January 1, 2026 after enhanced ARPA/IRA subsidies expired December 31, 2025"
  source: "the cited source, the cited source, the cited source"
  date: "2026-01-01"
price_band: "$9/month"
canonical_url: "https://saascode.ai/genesis/cliffwatch"
---

# Cliffwatch

> A continuous ACA-subsidy-cliff monitor for self-employed and small-business owners: it watches projected annual income against the 400% federal-poverty-level threshold and surfaces the moves that keep a household under it before the year closes.

[View the live Genesis record on saascode.ai](https://saascode.ai/genesis/cliffwatch)

## 1. The opportunity

For a self-employed founder or a small-business owner on a marketplace health plan, a good income year can quietly turn into a five-figure surprise. Cross the 400% federal-poverty-level line — even by a little — and the marketplace subsidy received across the year can be clawed back in full at filing; one documented case put the bill near $48,000. The cruelty is in the timing: the income that triggers the cliff is usually knowable months ahead, while there is still room to defer it or shift an expense, but the owner has no instrument watching the line. They find out in April, when nothing can be changed. These are exactly the people who feel it hardest — variable income, no finance team, no advisor tracking this between tax seasons — and right now they have nothing pointed at the problem.

## 2. Why now

This is a fresh problem with a hard, dated start, and that is what makes the moment.

**The cliff came back, and it came back on a date.** From 2021 through 2025, enhanced ARPA/IRA subsidies removed the hard 400% FPL cliff — the problem effectively did not exist. Those enhanced subsidies expired December 31, 2025, and the cliff was restored as of January 1, 2026, confirmed by multiple independent sources (the cited source, the cited source, the cited source — confirmed). For roughly four years there was no reason to build a monitor for a cliff that wasn't there; now there is, and the category is empty.

**Nobody is watching the line yet.** A market scan found free single-use subsidy calculators (the cited source, the cited source) but no ongoing income-monitoring product at any price — the closest comparison is annual tax-planning software, which is retrospective rather than proactive (market research — strong/moderate). The whitespace is not a guess; it is what the research turned up.

The window matters because the affected owners are living their first cliff year right now and discovering the exposure as they go. An early product accumulates the demographic and the mitigation know-how before anyone else notices the gap.

## 3. How it's solved today

Today there is essentially no continuous solution. An owner who is even aware of the cliff might run a free calculator once, plug in a guess at annual income, and get a static answer that is stale the moment their income moves. Most do not do even that — they keep their books in whatever bookkeeping tool they already use, watch revenue informally, and assume their accountant will flag anything important. The accountant, though, sees the full income picture once a year, at filing, after every mitigation window has closed. So the lived reality is: income drifts upward through the year unmonitored, the 400% line is crossed without anyone noticing, and the consequence arrives as a clawback at tax time with no remaining move to make. That recurring, knowable-but-unwatched gap is what any product here is replacing.

## 4. The differential angle

The non-obvious insight: the durable value is not the income projection — it is the mitigation-recommendation corpus that accumulates underneath it. Watching the line is the hook, but the asset is the body of strategy logic that grows every year as the tax rules shift: HSA contribution limits, Solo 401(k) and SEP-IRA caps, deduction floors, the timing levers that actually move modified adjusted gross income. Each year's tweaks compound into a reference library that maps a given owner's situation to the specific moves that keep them under the threshold, with dollar-impact estimates. Pair that with real case outcomes — owner avoided $X by doing Y before year-end — and the product becomes the de-facto reference for the ACA-cliff demographic. A generic calculator can tell you where the line is; the corpus tells you what to do about it, and that is the part a competitor cannot clone on day one.

## 5. Who pays & why + buyer psychology

The buyer is the self-employed founder or small-business owner on a marketplace plan whose income lands near the 400% FPL threshold — a tight, situation-defined segment (not a clean job title) but a precisely identifiable one: variable income, no finance staff, and personal exposure to the clawback. The willingness-to-pay logic is unusually legible because the downside is quantified and catastrophic — a single documented case at roughly $48,000 — against zero existing alternative to turn to. That said, there is no observed market price for this product because it does not exist yet at any price point; the inventor's instinct was consumer-level pricing, but consumer-level pricing implies consumer-level churn (a real risk — see section 6), so what the relief is worth, and how to price against a once-a-year-acute pain, is a genuinely open commercial question rather than a number to copy.

Buyer psychology: this is a fear-and-relief sale, not a feature sale. The owner is not shopping for income analytics — they are trying to not get blindsided by a five-figure bill they could have prevented. Speak to the catastrophe avoided and the dollars kept, and respect that the pain is sharp but seasonal: they feel it most when they sense a good year coming or when tax season scares them, and far less in between. Holding their attention across the quiet months is itself part of the product problem.

## 6. Domain constraints & messy reality

The realities here are non-negotiable and they bite:

- **Single-regulation dependency.** The entire reason this product exists is one policy state — the restored 400% FPL cliff. It could be legislated away again, just as the enhanced subsidies removed it for 2021-2025. Building on a single regulation is a strategic exposure, not a footnote; the corpus and any adjacent value have to be worth something even if the specific cliff changes.
- **The income data is messier than it looks.** Modified adjusted gross income for a self-employed household is not a number that falls cleanly out of a bookkeeping feed — it folds in business profit, deductions, retirement contributions, a spouse's income, and adjustments that the books alone do not capture. A naive product that equates 'revenue in the accounting tool' with MAGI will be confidently wrong in exactly the cases that matter.
- **The public health-coverage data path is rough.** The relevant the cited source data is available as published datasets (the cited source), not as a formal, traditional public REST API — verified as real but limited. Anything that depends on programmatic, real-time marketplace data has to be designed around that constraint, not assumed away.
- **Consumer economics, consumer churn.** A low monthly price aimed at individuals implies high churn once the immediate scare passes, especially after the first plan-year. The product has to earn renewal in the quiet months — with the annual report, the deepening mitigation corpus, or an expanded job — or it leaks customers as fast as it lands them.

## 7. What "working" looks like

The product is working when an owner is warned with enough lead time to actually act — when a projected approach to the 400% line surfaces while there is still room to defer income or time an expense, and the owner takes a recommended move and stays under the threshold. Concretely: a household that would have been blindsided instead gets an alert mid-year, makes an HSA or retirement deferral they would not otherwise have timed, and sees an annual report at year-end showing actual income versus projected and the subsidy preserved. If owners are only learning the bad news after the windows close, the product is not working — however accurate the projection looked.

## 8. Adjacent variants

The same shape — watch a situation-defined SMB-owner financial line continuously and recommend timed moves — points at neighboring buyers, not just feature cuts. Adjacent directions include:
- **The once-a-year tax-season SMB-owner tool** (the Stubreckon neighbor) shares the same buyer psychology — an owner who engages around tax season and needs to be met where their attention already is. The cliff monitor could live alongside that seasonal relationship rather than fighting for its own.
- **The broader small-business-owner / payroll segment**  is the same demographic seen through a different financial pain. The owner who needs cliff monitoring also has payroll, intake, and compliance lines that could plug into the same trusted relationship and the same understanding of their income picture.

The core that stays is the compounding mitigation/strategy corpus and the continuous-versus-episodic insight; the specific line being watched and the owner sub-segment are what change.

## 9. Open questions to resolve before you build

These decisions are most of the actual work, and they are yours to make:

- **What income source do you trust, and how far.** Owners keep their books in different tools, and the books are not MAGI. Which bookkeeping connections (if any) you support versus manual entry, and how you close the gap between accounting revenue and true modified adjusted gross income, is the central modeling decision — get it wrong and the alerts are noise. Source and validate this carefully.
- **How you get marketplace and poverty-level data.** The the cited source data is datasets, not a clean REST API. Where the FPL thresholds, plan, and subsidy data come from, how fresh they need to be, and what your fallback is when the public data path is awkward — all yours to figure out.
- **How the mitigation corpus accumulates and stays current.** The compounding asset is real but it has to be built and maintained: how you encode each year's HSA/401(k)/SEP-IRA/deduction changes, how you turn a household's situation into a ranked set of moves with dollar estimates, and how you keep that fresh as the law shifts every year. This is the moat — design how it grows.
- **Whether you give advice or information.** Recommending specific tax moves with dollar impacts sits near the line of regulated tax advice. How you frame recommendations, what disclaimers and guardrails you need, and whether a human professional is in the loop is a posture decision with legal weight — decide it early, not after launch.
- **How you survive the regulation risk and the churn.** If the cliff can be legislated away and consumer pricing implies high churn, what makes the product worth keeping in a quiet year or a changed policy? Whether the answer is a broader financial-monitoring job, an annual-report habit, or a different buyer entirely, pick the durability story deliberately — it shapes the whole product.

## 10. How to use this with your AI

This is a direction brief, not a build spec. When you hand it to your AI assistant, do not let it jump to architecture, integrations, or a data model. First have it restate, in its own words, who the buyer is and the exact pain — the owner blindsided by a clawback they could have prevented. Then work through the open questions in section 9 one at a time, making your assumptions explicit and deciding each deliberately before any code or schema. The value here is the opportunity and the angle; the build is yours, and the answers you choose against these open questions are what make it your product and not a clone.
