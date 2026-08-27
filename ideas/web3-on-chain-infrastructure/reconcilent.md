---
name: "Reconcilent"
slug: "reconcilent"
category: "Web3 & On-chain Infrastructure"
tags:
  - "web3"
  - "on-chain-infrastructure"
buyer:
  name: "A crypto fund or capital allocator that has to defend its on-chain signals to limited partners"
why_now: "Then Nansen launched x402: as of April 16 2026 its API is callable pay-per-call at roughly $0.01-0.05 per call settled in USDC, with no API key required (Source: docs.nansen.ai — confirmed)"
market_signal:
  summary: "Nansen x402 composable pay-per-call live (April 16 2026, $0.01-0.05/call USDC)"
  source: "the cited source"
  date: "2026-04-16"
price_band: "$499–$4,999/month"
canonical_url: "https://saascode.ai/genesis/reconcilent"
---

# Reconcilent

> A multi-source on-chain intelligence API that runs the same query across major data providers, resolves disagreements, and returns one signal with an LP-explainable methodology-delta report.

[View the live Genesis record on saascode.ai](https://saascode.ai/genesis/reconcilent)

## 1. The opportunity

The buyer is the operator accountable for this workflow at an organization outside the dominant vendor ecosystems. The numbers diverge because each vendor labels entities differently,
deduplicates MEV differently, and windows time differently — and none of them will tell you
why their answer disagrees with a competitor's, because admitting the delta undermines their
own authority. So the analyst picks a source, hopes it's the right one, and has nothing
auditable to put in front of a limited partner who asks how the quarterly report was built.

The opening is a layer that sits above the vendors instead of competing with them: pull the
same query against all of them, resolve entities and time windows, diff the methodologies,
and emit a single conflict-resolved signal alongside a report that explains — in terms an LP
can read — exactly where and why the sources differed. The buyer isn't being sold another
data feed. They're being sold the one thing none of their existing feeds can give them: a
defensible, single source of truth.

## 2. Why now

This was structurally impossible until a few weeks before the market window opened, and the
thing that changed is specific and dated.

The buyer is the operator accountable for this workflow at an organization outside the dominant vendor ecosystems. For the first time, a
premium data vendor became composable on a per-query basis instead of behind a six-figure
contract. The access wall that made this category unbuildable came down weeks before this
idea existed.

The market spans several established vendors, but none covers the complete capability described here. The cost of querying
many sources at once has collapsed into reach.

Teams currently assemble this workflow across multiple vendor platforms and manual steps; no single product covers the full job. The pain is loud and the lane
is empty at the same moment the access cost dropped.

The window matters because the composability is new and the category is unclaimed: an early
mover starts accumulating the cross-vendor disagreement data before anyone else treats it as
an asset worth keeping.

## 3. How it's solved today

Right now the work is manual and lossy. An analyst pulls a figure from one vendor, opens a
second vendor to cross-check it, and when the two disagree there is no principled way to
reconcile them — so they pick the source they trust most, or average, or escalate to a
colleague who picks for them. The reasoning behind the choice lives in a Slack thread or in
someone's head, not in a record. When an LP later asks why the quarterly report shows a
particular number, the fund cannot reconstruct which vendor it came from or why that vendor
was trusted over the others. Every reconciliation is redone from scratch the next quarter,
and the institutional memory of "Nansen and Glassnode always disagree on this because of how
they window time" never gets written down. This is the concrete, recurring reality any
product here is replacing.

## 4. The differential angle

The non-obvious insight: the durable value isn't the reconciliation logic — it's the
vendor-methodology corpus that accumulates underneath it. Every reconciliation pass annotates
why two vendors disagree: different entity labels, different MEV deduplication, different time
windows. After about 90 days that annotated corpus, not the code, is the IP — it's a map of
how the entire on-chain data industry diverges from itself, which no single vendor can build
because no vendor will diff its own methodology against a competitor's.

The second move is a reframe: treat vendor disagreement as a first-class data point rather
than an error to paper over. Instead of forcing a single answer, surface the divergence the
way an operations team surfaces an incident — with the conflict, its cause, and its
resolution all recorded. That turns the thing analysts hate (the sources don't agree) into
the product's most valuable output. And because the LP-explainable methodology-delta export
becomes the artifact a fund files with its quarterly reporting, the switching cost is
documentation continuity — once your reports are the audit trail, leaving means breaking the
continuity of your own paper record. That is a structural lock the incumbents cannot reach
down to occupy.

## 5. Who pays, and why

The buyer is on the fund side — a crypto fund or capital allocator that has to defend its
on-chain signals to limited partners. The pain is felt by whoever owns research diligence and
quarterly reporting; be honest that the exact decision-making role is the loose part of this
picture, while the segment and the budget are not. There is an observed spend band for
productized vendor diligence of roughly $1K-15K/mo (TRM signal) — treat that as a market
reference point, not a fixed model; your pricing is yours to set against the auditability you
deliver and the size of fund you land.

**Buyer psychology:** this buyer isn't shopping for more data — they already drown in it. They're shopping for defensibility. The emotional driver is the LP conversation they can't
win today: the question "how do you know this number is right?" that they currently answer
with a shrug. Sell to that moment. Speak to the audit trail, the single source of truth, and
the report they can hand an LP without flinching — not to the cleverness of the
reconciliation engine.

## 6. Domain constraints & messy reality

This layer is only as trustworthy as the sources beneath it, and that cuts both ways:

- **Composability is a dependency, not a guarantee.** The whole model rests on the upstream
  vendors staying queryable on the terms that made this possible. If a vendor changes its
  pricing, its rate limits, or its access model, the reconciliation degrades. One of the six
  named sources (blockdb-io) is only partially verified with an unconfirmed URL — a reminder
  that not every upstream is equally solid, and reconciliation quality depends on every one of
  them staying composable.
- **Rate limits and per-call costs are real.** Nansen's x402 runs at a documented 5 req/s per
  wallet and bills per call; querying many vendors for every signal has a COGS that scales
  with usage. The naive build that fans out every query to every vendor on every request will
  be slow and expensive — caching, batching, and deciding which sources to consult when are
  part of the real problem.
- **Reconciliation is genuinely hard, not a diff.** Entity resolution across vendors that
  label the same wallet differently, normalizing time windows that don't line up, and
  distinguishing a real disagreement from a stale cache are the messy edges. A product that
  assumes the sources are cleanly comparable doesn't survive contact with the data.
- **Trust and cyclicality are load-bearing.** The output is meant to be an audit artifact, so
  a wrong reconciliation has reputational weight with the buyer's own LPs. And crypto research
  spend is cyclical — the buyer pool contracts sharply in downturns — so the product has to be
  valuable enough to survive a market that periodically stops spending.

## 7. What "working" looks like

The product is succeeding when an analyst can ask one question and get back one
conflict-resolved answer with the disagreements explained, instead of opening six tabs and
guessing. Concretely: the fund stops re-litigating the same vendor disagreements every
quarter because the corpus already knows why they diverge; the methodology-delta report is
something the fund actually files with its LP reporting; and an LP's "how do you know this is
right?" has a documented answer. If the sources still have to be reconciled by hand and the
reasoning still lives in someone's head, it isn't working — however clean the API looks.

## 8. Adjacent variants

The same engine — sit above multiple sources, resolve their disagreements, and keep the
annotated divergence as the compounding asset — points at neighboring opportunities. Adjacent directions include:
- **Oracle-divergence reconciliation** (the lineage that Solversleuth represents) — the same
  resolve-the-disagreement move applied to on-chain price oracles rather than data vendors.
- **A crypto-native sibling surface** (in an adjacent direction) — the reconciled signal
  feeding a fund-facing product rather than sitting as a raw API.
- standardizing the underlying
  event data the reconciliation consumes, so the normalization layer becomes reusable.
- **An adjacent insights surface** (toward Insighty) — turning the resolved signals and the
  divergence corpus into a higher-level analytics product for the same buyer.

The core stays — cross-source disagreement, annotated and accumulated, as the compounding
asset; the surface and the sub-segment change.

## 9. Open questions to resolve before you build

These are the decisions that turn this direction into a product. How you answer them is most
of the actual work — and they're yours.

- **Which sources, and how many at once.** Six named vendors is the ambition, but each has
  different access terms, pricing, and reliability (one is only partially verified). Which
  sources you start with, how you handle one going down or changing its terms, and whether you
  query all of them per request or selectively — all yours to source and validate.
- **The cost and latency model.** Per-call upstream costs and rate limits mean fan-out is
  expensive. How you cache, batch, and decide which vendors to consult for a given query is a
  core design decision with direct margin and speed consequences. Treat any specific caching
  or settlement-rail choice as a decision to make deliberately, not a default to inherit.
- **What reconciliation actually means.** Where you draw the line between "these vendors
  genuinely disagree" and "one is stale or wrong," how you resolve entity labels that don't
  match across vendors, and how much you automate versus surface for a human to judge — this
  is the heart of the product and the hardest part.
- **How the corpus accumulates.** The methodology corpus is the moat, but it has to be built:
  how you capture each disagreement and its cause, how you keep that knowledge fresh as
  vendors change their methods, and how you turn it into the LP-explainable export. Design how
  it compounds — that is the defensibility.
- **Where you start.** One query type, one pair of vendors, one fund segment is the sane
  beachhead — but which one, and how you expand (by source? by signal type? by fund size?),
  shapes the whole product. Pick the slice where the disagreement hurts most and the sources
  are easiest to compare.

## 10. How to use this with your AI

This is a direction brief, not a build spec. When you take it to your AI assistant, don't let
it jump straight to architecture or pick an API and a stack for you. First have it restate
the buyer and their pain in its own words — who is defending a number to an LP, and why
today's tools fail them. Then work through the open questions in section 9: make your
assumptions about sources, cost model, and what reconciliation means explicit, and decide
each one deliberately before any code or schema. The value here is the opportunity and the
angle; the build is yours to own, and the decisions you make against these open questions are
what make it yours and not a clone.
