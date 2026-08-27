---
name: "Carrierloom"
slug: "carrierloom"
category: "Insurance & Insurtech"
tags:
  - "insurance"
  - "insurtech"
buyer:
  name: "The developer or operator building insurance-AI agents and marketplaces across more than one carrier -- the party that today wires each carrier MCP by hand and re-does it with every new server. Note: the segment is real and confirmed, but this idea did NOT arrive with a named role, company size, or budget line, so treat the buyer as a hypothesis to validate, not a profiled persona."
why_now: "This could not have existed even a year ago, and the reason is simply that the things being aggregated did not exist yet. **The carrier MCPs are real, and they are weeks-to-months old.** Sure launched what it billed as the insurance industry's first MCP capability on June 10, 2025, enabling AI agents to quote, bind, and service policies (source: Sure press release -- verified). The Root platform MCP server has been on npm since July 10, 2025 and has shipped 34 versions, exposing create-quote, create-policyholder, and issue-policy tools across sandbox and production (source: npm registry -- verified). Buddy MCP has been in early access since April 20, 2026, doing quote/bind/pay through its ION Engine (source: Buddy blog -- verified). And BriteCore announced its Open MCP Service on May 20, 2026 -- two days before the market window opened -- governing policy, billing, claims, and document APIs with built-in auth, rate-limiting, and audit (source: GlobeNewswire / AP -- verified). The thing you would aggregate has only just come into existence. **The fragmentation is the signal.** Eight live carrier servers inside twelve months, each carrier-by-carrier, is exactly the proliferation that makes a normalizing aggregator necessary rather than optional -- the Plaid pattern only exists because the underlying surfaces multiplied and refused to converge. **The seat is still empty.** No multi-carrier MCP aggregator exists at any price today. The nearest things are not substitutes: Treppy's MCP server is travel-insurance only and not multi-line, InsureMO is REST-only orchestration rather than an MCP aggregator, and Duck Creek announced an MCP/A2A gateway on May 18, 2026 that is carrier-side -- serving carriers, not the agent-developer side of the market (source: market scan -- verified). The gap is confirmed real, and the window is open precisely because the category is days old."
market_signal:
  summary: "Sure MCP live -- industry-first insurance MCP, launched June 10 2025"
  source: "sureapp.com press release (verified)"
  date: "2025-06-10"
price_band: "Embedded-insurance builders: $999-$2,999/mo gateway + $0.10-$0.50 per quote.; AI-agent developers: $99/mo dev tier + $0.05 per MCP call"
canonical_url: "https://saascode.ai/genesis/carrierloom"
---

# Carrierloom

A normalized multi-carrier MCP gateway that federates the insurance carriers' new MCP servers behind a single authenticated endpoint -- the Plaid for insurance MCP.

[Read Carrierloom on SaaSCode](https://saascode.ai/genesis/carrierloom)

## The opportunity

An AI agent that quotes, binds, or services insurance has to speak to a different carrier MCP server for every carrier it touches -- and there are already eight of them, each with its own auth, its own tool names, and its own quirks, the newest only days old. A developer building anything that spans carriers wires each one by hand, re-learns each surface, and re-does the work every time another carrier ships a server. There is no single place to plug in.

## Why now

This could not have existed even a year ago, and the reason is simply that the things being aggregated did not exist yet. **The carrier MCPs are real, and they are weeks-to-months old.** Sure launched what it billed as the insurance industry's first MCP capability on June 10, 2025, enabling AI agents to quote, bind, and service policies (source: Sure press release -- verified). The Root platform MCP server has been on npm since July 10, 2025 and has shipped 34 versions, exposing create-quote, create-policyholder, and issue-policy tools across sandbox and production (source: npm registry -- verified). Buddy MCP has been in early access since April 20, 2026, doing quote/bind/pay through its ION Engine (source: Buddy blog -- verified). And BriteCore announced its Open MCP Service on May 20, 2026 -- two days before the market window opened -- governing policy, billing, claims, and document APIs with built-in auth, rate-limiting, and audit (source: GlobeNewswire / AP -- verified). The thing you would aggregate has only just come into existence. **The fragmentation is the signal.** Eight live carrier servers inside twelve months, each carrier-by-carrier, is exactly the proliferation that makes a normalizing aggregator necessary rather than optional -- the Plaid pattern only exists because the underlying surfaces multiplied and refused to converge. **The seat is still empty.** No multi-carrier MCP aggregator exists at any price today. The nearest things are not substitutes: Treppy's MCP server is travel-insurance only and not multi-line, InsureMO is REST-only orchestration rather than an MCP aggregator, and Duck Creek announced an MCP/A2A gateway on May 18, 2026 that is carrier-side -- serving carriers, not the agent-developer side of the market (source: market scan -- verified). The gap is confirmed real, and the window is open precisely because the category is days old.

## Who buys

The developer or operator building insurance-AI agents and marketplaces across more than one carrier -- the party that today wires each carrier MCP by hand and re-does it with every new server. Note: the segment is real and confirmed, but this idea did NOT arrive with a named role, company size, or budget line, so treat the buyer as a hypothesis to validate, not a profiled persona.

## Product direction

A normalized, multi-carrier MCP gateway that federates Sure MCP, BriteCore Open MCP, @rootplatform/mcp-server, Buddy MCP, and community MCP servers behind a single authenticated MCP endpoint. The "Plaid for insurance MCP."

- A single normalized MCP endpoint that fronts every carrier server, so an agent integrates once instead of carrier-by-carrier.
- A carrier-MCP routing matrix plus an appetite cache that gets more valuable with every carrier added -- a network effect on the aggregation side that no single carrier can build.
- A neutral position carriers structurally cannot occupy: a carrier will never normalize a competitor's surface, so the aggregation layer is open.

## Proposed price band

Embedded-insurance builders: $999-$2,999/mo gateway + $0.10-$0.50 per quote.; AI-agent developers: $99/mo dev tier + $0.05 per MCP call

## Market signal

Sure MCP live -- industry-first insurance MCP, launched June 10 2025

Source: sureapp.com press release (verified)

Signal date: 2025-06-10

## Full page

[Explore the complete Carrierloom page on saascode.ai](https://saascode.ai/genesis/carrierloom).
