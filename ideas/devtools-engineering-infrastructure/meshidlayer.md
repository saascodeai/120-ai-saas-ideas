---
name: "MeshIDLayer"
slug: "meshidlayer"
category: "Devtools & Engineering Infrastructure"
tags:
  - "devtools"
  - "engineering-infrastructure"
buyer:
  name: "Platform and security engineering at large enterprises (1000+ employees) -- the team that owns how agents are allowed to touch internal systems and who is on the hook when an auditor asks which user an agent acted as."
why_now: "This became buildable only very recently, and several things moved at once. **The primitive is new.** MCP only became an enterprise primitive within roughly the last year. The gap between agents and tools is younger than the products that would fill it -- which is exactly why the opening exists, and also why it will not stay open long. **The delegation standard reached the boundary.** The standard for exchanging one token for another so an agent can act on behalf of a specific user (RFC 8693 token exchange) landed in production gateways as of April 2026. Before that, carrying a real user identity across the boundary programmatically was not a clean, supported path; now it is a named mechanism vendors are shipping. (Source: vendor documentation -- confirmed.) **The mandates create urgency.** State and regional logging and AI-governance mandates are taking effect across 2026, raising the bar on attribution and on how long audit evidence must be retained. For a security buyer, that converts a nice-to-have into a dated obligation. (Source: regulatory tracking -- strong.) **Capital is flowing in.** A large fund aimed at agent infrastructure was announced in 2026, a signal that the category is being taken seriously and that the window is competitive, not sleepy. (Source: market signal -- strong.) The window matters in both directions: the pain and the enabling standard are recent enough that the category is not yet settled, but the motion into this gap is already visible -- so the advantage goes to whoever earns integration depth and policy adoption before it crowds."
market_signal:
  summary: "Gateway shipping the RFC 8693 token-exchange standard for agent delegation as of April 2026"
  source: "Vendor documentation"
  date: "2026-04"
price_band: "$2K/mo for 50 agents, $10K/mo for 250 agents, $50K/mo enterprise unlimited + per-policy-evaluation metered tier"
canonical_url: "https://saascode.ai/genesis/meshidlayer"
---

# MeshIDLayer

An identity-aware gateway that propagates each user's SSO identity through the agent-to-tool boundary as short-lived on-behalf-of tokens, so every action an agent takes is attributable to a real person and checked against policy.

[Read MeshIDLayer on SaaSCode](https://saascode.ai/genesis/meshidlayer)

## The opportunity

An enterprise wires Claude Code, Cursor, and Copilot to its GitHub, Jira, and internal MCP servers, and discovers the connections run on shared machine-to-machine secrets. The moment an agent crosses into a tool, the human who triggered it is gone -- every action looks like the same service account. Security cannot answer 'which user did this,' policy cannot scope an agent to one person's access, and the audit trail the new logging mandates demand simply does not exist. The pain is verbatim from practitioners: user auth context disappears at the server boundary.

## Why now

This became buildable only very recently, and several things moved at once. **The primitive is new.** MCP only became an enterprise primitive within roughly the last year. The gap between agents and tools is younger than the products that would fill it -- which is exactly why the opening exists, and also why it will not stay open long. **The delegation standard reached the boundary.** The standard for exchanging one token for another so an agent can act on behalf of a specific user (RFC 8693 token exchange) landed in production gateways as of April 2026. Before that, carrying a real user identity across the boundary programmatically was not a clean, supported path; now it is a named mechanism vendors are shipping. (Source: vendor documentation -- confirmed.) **The mandates create urgency.** State and regional logging and AI-governance mandates are taking effect across 2026, raising the bar on attribution and on how long audit evidence must be retained. For a security buyer, that converts a nice-to-have into a dated obligation. (Source: regulatory tracking -- strong.) **Capital is flowing in.** A large fund aimed at agent infrastructure was announced in 2026, a signal that the category is being taken seriously and that the window is competitive, not sleepy. (Source: market signal -- strong.) The window matters in both directions: the pain and the enabling standard are recent enough that the category is not yet settled, but the motion into this gap is already visible -- so the advantage goes to whoever earns integration depth and policy adoption before it crowds.

## Who buys

Platform and security engineering at large enterprises (1000+ employees) -- the team that owns how agents are allowed to touch internal systems and who is on the hook when an auditor asks which user an agent acted as.

## Product direction

Identity-Aware MCP Gateway for enterprise — propagates Okta/Auth0/Entra user identity through the agent-to-tool boundary as short-lived OAuth-on-behalf-of tokens with per-request user metadata injection. Sits between agent runtimes (Claude Code, Cursor, Copilot, OpenAI Codex, in-house custom) and MCP servers (GitHub, Jira, Confluence, internal tools). Replaces M2M shared-secret connections with per-user token mint + per-request audit trail. The "Clerk for Agent-to-Machine."

- A direction into the identity-and-audit layer of enterprise agent infrastructure as MCP becomes a standard primitive
- A wedge defined by a named, recent practitioner pain (user auth context lost at the tool boundary) rather than a speculative one
- An accumulating moat thesis: integration density across identity providers and tool servers, plus a policy dialect teams learn, plus a long-retention audit contract
- A clear-eyed read on a contested gap -- the brief tells you exactly who is already moving into it

## Proposed price band

$2K/mo for 50 agents, $10K/mo for 250 agents, $50K/mo enterprise unlimited + per-policy-evaluation metered tier

## Market signal

Gateway shipping the RFC 8693 token-exchange standard for agent delegation as of April 2026

Source: Vendor documentation

Signal date: 2026-04

## Full page

[Explore the complete MeshIDLayer page on saascode.ai](https://saascode.ai/genesis/meshidlayer).
