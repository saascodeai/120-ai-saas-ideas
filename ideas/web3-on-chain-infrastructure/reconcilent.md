---
name: "Reconcilent"
slug: "reconcilent"
category: "Web3 & On-chain Infrastructure"
tags:
  - "web3"
  - "on-chain-infrastructure"
buyer:
  name: "A crypto fund or capital allocator that has to defend its on-chain signals to limited partners. They already carry a productized-diligence budget; the reconciliation report is what turns a single-vendor guess into an auditable source-of-truth they can put in front of an LP."
why_now: "This was structurally impossible until a few weeks before the market window opened, and the thing that changed is specific and dated. **The barrier broke (the unlock).** Reconciling six data vendors used to mean signing six separate enterprise contracts — on the order of $25K+/yr each — which put a multi-vendor meta-layer out of reach for anyone but the largest funds. Then Nansen launched x402: as of April 16 2026 its API is callable pay-per-call at roughly $0.01-0.05 per call settled in USDC, with no API key required (Source: docs.nansen.ai — confirmed). For the first time, a premium data vendor became composable on a per-query basis instead of behind a six-figure contract. The access wall that made this category unbuildable came down weeks before this idea existed. **The supporting sources are already cheap or free.** DeFiLlama exposes 31 free endpoints (TVL, yields, DEX volumes, fees) with a Pro tier at $300/mo; Dune offers a free tier of 2,500 query credits/mo with paid plans from $399/mo; Token Metrics runs a free Basic tier and paid tiers from $99/mo (Source: vendor pricing pages — confirmed). The cost of querying many sources at once has collapsed into reach. **Nobody has built the layer.** No direct reconciliation competitor exists at any price point — the closest thing today is an analyst running Nansen and Dune side by side and eyeballing the gap (Source: vendor pricing review — strong). The pain is loud and the lane is empty at the same moment the access cost dropped. The window matters because the composability is new and the category is unclaimed: an early mover starts accumulating the cross-vendor disagreement data before anyone else treats it as an asset worth keeping."
market_signal:
  summary: "Nansen x402 composable pay-per-call live (April 16 2026, $0.01-0.05/call USDC)"
  source: "docs.nansen.ai"
  date: "2026-04-16"
price_band: "Head of Quantitative Research / CIO at crypto-native funds ($50M-$1B AUM); Pricing anchor: Glassnode Institutional starts $999/mo; Nansen Alpha is $150/mo retail and $25K+/yr institutional; Bloomberg Terminal $24K/yr/seat.; Reconcilent: $499/mo Solo Analyst / $1,499/mo Fund / $4,999/mo Multi-Strategy with x402 metered overage at 2x upstream call cost"
canonical_url: "https://saascode.ai/genesis/reconcilent"
---

# Reconcilent

A multi-source on-chain intelligence API that runs the same query across Nansen, Dune, DeFiLlama, Glassnode and Token Metrics, resolves where they disagree, and returns a single signal with an LP-explainable methodology-delta report.

[Read Reconcilent on SaaSCode](https://saascode.ai/genesis/reconcilent)

## The opportunity

An analyst at a crypto fund pulls wallet flow from Nansen, cross-checks TVL on DeFiLlama, sanity-checks against Dune, and gets three different numbers for what should be the same fact. Nobody can say which is right, because each vendor labels entities, deduplicates MEV, and windows time differently — and none of them will diff their own methodology against a competitor's. So the analyst picks one source, hopes, and has nothing defensible to hand an LP who asks why the quarterly report says what it says.

## Why now

This was structurally impossible until a few weeks before the market window opened, and the thing that changed is specific and dated. **The barrier broke (the unlock).** Reconciling six data vendors used to mean signing six separate enterprise contracts — on the order of $25K+/yr each — which put a multi-vendor meta-layer out of reach for anyone but the largest funds. Then Nansen launched x402: as of April 16 2026 its API is callable pay-per-call at roughly $0.01-0.05 per call settled in USDC, with no API key required (Source: docs.nansen.ai — confirmed). For the first time, a premium data vendor became composable on a per-query basis instead of behind a six-figure contract. The access wall that made this category unbuildable came down weeks before this idea existed. **The supporting sources are already cheap or free.** DeFiLlama exposes 31 free endpoints (TVL, yields, DEX volumes, fees) with a Pro tier at $300/mo; Dune offers a free tier of 2,500 query credits/mo with paid plans from $399/mo; Token Metrics runs a free Basic tier and paid tiers from $99/mo (Source: vendor pricing pages — confirmed). The cost of querying many sources at once has collapsed into reach. **Nobody has built the layer.** No direct reconciliation competitor exists at any price point — the closest thing today is an analyst running Nansen and Dune side by side and eyeballing the gap (Source: vendor pricing review — strong). The pain is loud and the lane is empty at the same moment the access cost dropped. The window matters because the composability is new and the category is unclaimed: an early mover starts accumulating the cross-vendor disagreement data before anyone else treats it as an asset worth keeping.

## Who buys

A crypto fund or capital allocator that has to defend its on-chain signals to limited partners. They already carry a productized-diligence budget; the reconciliation report is what turns a single-vendor guess into an auditable source-of-truth they can put in front of an LP.

## Product direction

Multi-source on-chain intelligence reconciliation API + dashboard. Pulls the same query against Nansen, Dune, DeFiLlama, Glassnode, blockdb-io, and Token Metrics, runs entity-resolution + time-window normalization + methodology diffing, and emits a single conflict-resolved signal with full source citations, per-vendor variance, and an LP-explainable "methodology delta" report. Treats vendor disagreement as a first-class data point (DevOps "incident" model — GPT's unique transplant) instead of forcing a single answer.

- A vendor-methodology corpus that compounds with every reconciliation pass and becomes the real IP after roughly 90 days
- An LP-explainable methodology-delta artifact that makes the buyer's quarterly reporting auditable
- A meta-layer position no single data vendor can occupy, because each is structurally unable to diff its own methodology against a rival's

## Proposed price band

Head of Quantitative Research / CIO at crypto-native funds ($50M-$1B AUM); Pricing anchor: Glassnode Institutional starts $999/mo; Nansen Alpha is $150/mo retail and $25K+/yr institutional; Bloomberg Terminal $24K/yr/seat.; Reconcilent: $499/mo Solo Analyst / $1,499/mo Fund / $4,999/mo Multi-Strategy with x402 metered overage at 2x upstream call cost

## Market signal

Nansen x402 composable pay-per-call live (April 16 2026, $0.01-0.05/call USDC)

Source: docs.nansen.ai

Signal date: 2026-04-16

## Full page

[Explore the complete Reconcilent page on saascode.ai](https://saascode.ai/genesis/reconcilent).
