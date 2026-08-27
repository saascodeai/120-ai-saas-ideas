---
name: "Mcpregistry"
slug: "mcpregistry"
category: "Cybersecurity, Identity & Threat Intelligence"
tags:
  - "cybersecurity"
  - "identity"
  - "threat-intelligence"
buyer:
  name: "The platform that runs MCP-based agent orchestration -- the security or platform-engineering owner inside a tool like an agentic IDE or coding assistant whose users install third-party MCP servers and who carries the blame when one of them turns out to be hostile. It is a B2B platform contract, not a per-developer tool, and it lands against an existing security/supply-chain budget rather than a new line nobody owns."
why_now: "This became buildable only in the last year, and several things converged at once. **MCP became a platform primitive.** The protocol crossed from a curiosity into infrastructure that agent platforms build on -- and the moment a thing becomes infrastructure is the moment its supply chain needs a trust layer. The need did not exist at toy scale; it exists now because real platforms are exposing real install surfaces. **The gap got named out loud.** A March 2026 Cloud Security Alliance report documented the trust gap between delegating agents -- zero verification of what one agent hands to another. (Source: Cloud Security Alliance -- strong.) In the same window, three independent Show HN projects appeared within weeks of each other attacking MCP server trust from different directions -- the kind of simultaneous, uncoordinated effort that signals a real hole rather than one team's hunch. **The substrate is now off-the-shelf.** A public keyless-signing transparency log runs as a free service with a published reliability target and a REST API, so an immutable, publicly verifiable attestation record does not have to be invented. (Source: Sigstore Rekor public instance -- confirmed.) Sandbox-detonation compute is available at published per-second pricing with a free starting tier, so running untrusted code in isolation is a metered utility rather than a research project. (Source: E2B pricing -- confirmed.) And critically, no live MCP-specific trust registry or attestation product exists today -- the closest open-source effort lists MCP attestation as a feature but is alpha and not productized as a registry. (Source: Market research -- confirmed; AIM, Apache-2.0 -- moderate.) The gap is real, named, and currently unoccupied. The window matters because primitives get their canonical trust source early, and usually only once. Whoever becomes the place platforms query first accumulates the behavioral data and the contracts before the category settles."
market_signal:
  summary: "Cloud Security Alliance report on the agent-delegation trust gap (March 2026)"
  source: "Cloud Security Alliance"
  date: "2026-03"
price_band: "$99/mo Indie (1K attestation checks/mo, queryable registry), $499/mo Platform (50K checks + private MCP catalog), $4,999/mo Enterprise (unlimited + on-prem registry + custom signing CA)"
canonical_url: "https://saascode.ai/genesis/mcpregistry"
---

# Mcpregistry

A signed trust registry for the MCP-server ecosystem: each server is detonated in a sandbox, its real capability usage is traced, an attestation is signed and anchored, and the whole thing is exposed as a queryable risk API for the platforms running AI agents.

[Read Mcpregistry on SaaSCode](https://saascode.ai/genesis/mcpregistry)

## The opportunity

An AI-agent platform lets its users install third-party MCP servers, and every one of them is a piece of someone else's code that can read files, call networks, and act on the user's behalf. Right now the platform has no way to answer the only question that matters before an install -- is this server safe? -- short of reading the source by hand, every release, for every server. There is no agreed-on trust source the way there is for container images or signed packages, so the risk sits unmanaged at the exact layer that is exploding fastest.

## Why now

This became buildable only in the last year, and several things converged at once. **MCP became a platform primitive.** The protocol crossed from a curiosity into infrastructure that agent platforms build on -- and the moment a thing becomes infrastructure is the moment its supply chain needs a trust layer. The need did not exist at toy scale; it exists now because real platforms are exposing real install surfaces. **The gap got named out loud.** A March 2026 Cloud Security Alliance report documented the trust gap between delegating agents -- zero verification of what one agent hands to another. (Source: Cloud Security Alliance -- strong.) In the same window, three independent Show HN projects appeared within weeks of each other attacking MCP server trust from different directions -- the kind of simultaneous, uncoordinated effort that signals a real hole rather than one team's hunch. **The substrate is now off-the-shelf.** A public keyless-signing transparency log runs as a free service with a published reliability target and a REST API, so an immutable, publicly verifiable attestation record does not have to be invented. (Source: Sigstore Rekor public instance -- confirmed.) Sandbox-detonation compute is available at published per-second pricing with a free starting tier, so running untrusted code in isolation is a metered utility rather than a research project. (Source: E2B pricing -- confirmed.) And critically, no live MCP-specific trust registry or attestation product exists today -- the closest open-source effort lists MCP attestation as a feature but is alpha and not productized as a registry. (Source: Market research -- confirmed; AIM, Apache-2.0 -- moderate.) The gap is real, named, and currently unoccupied. The window matters because primitives get their canonical trust source early, and usually only once. Whoever becomes the place platforms query first accumulates the behavioral data and the contracts before the category settles.

## Who buys

The platform that runs MCP-based agent orchestration -- the security or platform-engineering owner inside a tool like an agentic IDE or coding assistant whose users install third-party MCP servers and who carries the blame when one of them turns out to be hostile. It is a B2B platform contract, not a per-developer tool, and it lands against an existing security/supply-chain budget rather than a new line nobody owns.

## Product direction

Trust registry for the MCP server ecosystem itself — a curated, signed catalog of MCP servers with permission graphs, supply-chain attestations, license audits, and behavioral risk scores. MCP-server publishers self-register; the registry detonates each in a sandbox, traces capability usage, signs an attestation, and exposes a queryable API: "is this MCP server safe to install in a production agent?" Sold as B2B subscription to platforms running MCP-based agent orchestration (Cursor, Claude Code via Anthropic, Continue, Cline).

- A defensible position as the canonical trust source for a primitive that is still too new to have one -- the registry itself becomes the reference the way keyless-signing transparency logs became canonical.
- A compounding behavioral dataset: what each MCP server actually does at runtime, not what its README claims, which is far harder to copy than a static scan.
- Sticky B2B platform contracts -- once a platform wires your risk API into its install flow, you are load-bearing infrastructure, not a swappable add-on.

## Proposed price band

$99/mo Indie (1K attestation checks/mo, queryable registry), $499/mo Platform (50K checks + private MCP catalog), $4,999/mo Enterprise (unlimited + on-prem registry + custom signing CA)

## Market signal

Cloud Security Alliance report on the agent-delegation trust gap (March 2026)

Source: Cloud Security Alliance

Signal date: 2026-03

## Full page

[Explore the complete Mcpregistry page on saascode.ai](https://saascode.ai/genesis/mcpregistry).
