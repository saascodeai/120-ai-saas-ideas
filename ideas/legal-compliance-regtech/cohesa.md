---
name: "Cohesa"
slug: "cohesa"
category: "Legal, Compliance & RegTech"
tags:
  - "legal"
  - "compliance"
  - "regtech"
buyer:
  name: "The compliance, risk, or AI-governance officer at a 1,000+ employee enterprise that ships AI agents -- the person personally accountable for EU AI Act, GDPR, and DORA exposure but who does not control how the engineering teams write code."
why_now: "This became buildable only recently, and the forcing function is a dated regulation, not a trend. **The deadline (the unlock).** The EU AI Act's Article 50 transparency obligations enforce as of August 2, 2026 -- confirmed by EU Commission guidelines published May 8, 2026. One narrow carve-out exists: Article 50(2) synthetic-content watermarking is delayed to December 2, 2026, and only for systems that predate August; the rest of Article 50 is live on the August date. For the first time, \"we'll get to AI governance eventually\" carries a concrete legal date instead of a vague intention. (Source: EU Commission AI Act guidelines -- digital-strategy.ec.europa.eu/ai-act, confirmed.) **The pattern is already validated in the open.** An open-source EU AI Act platform exists and proves the architecture works -- risk classification, an LLM guard layer, and supporting intelligence -- but it ships no commercial hosted tier; commercial licensing means contacting the author directly. A separate commercial policy-control-plane project exists under a source-available license. So the demand is demonstrated and the gap is specific: a developer-first SDK paired with a hosted control plane built for the compliance officer, with the enterprise checklist (single sign-on, role-based access, an SLA, audit support) that the OSS projects don't carry. (Source: github.com/SdSarthak/AegisAI, aegisai.systems -- confirmed.) **The compliance burden is now per-call, not per-project.** A reported scan of open-source AI projects found that 97% of their Python files fail EU AI Act Article 9 -- a signal that the obligations bite at the level of individual model calls, which is exactly where a library can intervene and a one-time review cannot. (Source: HN Show HN origin scan -- treat as an unverified directional signal, not a measured fact about your buyers.) The window matters: the August date is hard, the OSS field is moving, and whoever becomes the default dependency accumulates audit history -- and switching cost -- with every project that adopts it."
market_signal:
  summary: "EU AI Act Article 50 transparency obligations enforce Aug 2, 2026 (Article 50(2) synthetic-content watermarking delayed to Dec 2, 2026 for pre-August systems only); confirmed by EU Commission guidelines published May 8, 2026"
  source: "EU Commission AI Act guidelines (digital-strategy.ec.europa.eu/ai-act)"
  date: "2026-08-02"
price_band: "Developer/team tier $99-499/mo per project (BYOK Anthropic).; Enterprise tier $25K-$75K/year for compliance-officer dashboard, SSO, RBAC, SLA, on-prem deploy option, and audit support.; AegisAI's 211 forks at $0 = exact same TAM at $99/mo = ~$250K MRR floor before sales motion"
canonical_url: "https://saascode.ai/genesis/cohesa"
---

# Cohesa

A compliance-as-a-dependency library that makes EU AI Act, GDPR, and DORA obligations the default path for enterprise AI agent development, with a hosted dashboard for the compliance officer who has to sign off.

[Read Cohesa on SaaSCode](https://saascode.ai/genesis/cohesa)

## The opportunity

An enterprise ships AI agents faster than its compliance team can review them, and the EU AI Act's transparency obligations went live on August 2, 2026 with no grace period for new systems. Today that gap is closed by hand: a compliance officer chasing engineering teams for evidence that each model call kept a risk record, an audit trail, and a human-oversight path. The work is real, recurring, and lives in the seam between people who build AI and people who are accountable for it.

## Why now

This became buildable only recently, and the forcing function is a dated regulation, not a trend. **The deadline (the unlock).** The EU AI Act's Article 50 transparency obligations enforce as of August 2, 2026 -- confirmed by EU Commission guidelines published May 8, 2026. One narrow carve-out exists: Article 50(2) synthetic-content watermarking is delayed to December 2, 2026, and only for systems that predate August; the rest of Article 50 is live on the August date. For the first time, "we'll get to AI governance eventually" carries a concrete legal date instead of a vague intention. (Source: EU Commission AI Act guidelines -- digital-strategy.ec.europa.eu/ai-act, confirmed.) **The pattern is already validated in the open.** An open-source EU AI Act platform exists and proves the architecture works -- risk classification, an LLM guard layer, and supporting intelligence -- but it ships no commercial hosted tier; commercial licensing means contacting the author directly. A separate commercial policy-control-plane project exists under a source-available license. So the demand is demonstrated and the gap is specific: a developer-first SDK paired with a hosted control plane built for the compliance officer, with the enterprise checklist (single sign-on, role-based access, an SLA, audit support) that the OSS projects don't carry. (Source: github.com/SdSarthak/AegisAI, aegisai.systems -- confirmed.) **The compliance burden is now per-call, not per-project.** A reported scan of open-source AI projects found that 97% of their Python files fail EU AI Act Article 9 -- a signal that the obligations bite at the level of individual model calls, which is exactly where a library can intervene and a one-time review cannot. (Source: HN Show HN origin scan -- treat as an unverified directional signal, not a measured fact about your buyers.) The window matters: the August date is hard, the OSS field is moving, and whoever becomes the default dependency accumulates audit history -- and switching cost -- with every project that adopts it.

## Who buys

The compliance, risk, or AI-governance officer at a 1,000+ employee enterprise that ships AI agents -- the person personally accountable for EU AI Act, GDPR, and DORA exposure but who does not control how the engineering teams write code.

## Product direction

"Compliance-as-a-dependency" library (pip install / npm add / cargo add) that makes EU AI Act + GDPR + DORA compliant-by-default the path of least resistance for AI agent development at enterprise scale. Drop one decorator on your LLM call → automatic Article 9 risk record + Article 12 audit trail + Article 14 human-oversight hooks + Article 50 transparency marking + tamper-evident hash chain. Hosted dashboard for compliance officers to verify continuous compliance across all deployed AI agents.

- Owning the seam between AI engineering velocity and compliance accountability -- a relationship neither side currently owns end to end.
- A compounding audit-history asset: every project that adopts the library leaves a verifiable trail that is hard to walk away from.
- A wedge into adjacent regulated-AI workflows (vendor verification, denial of unsafe deployments, contract and policy enforcement) once the dependency is in the build.
- Position ahead of a hard, dated regulatory window rather than chasing it after the fact.

## Proposed price band

Developer/team tier $99-499/mo per project (BYOK Anthropic).; Enterprise tier $25K-$75K/year for compliance-officer dashboard, SSO, RBAC, SLA, on-prem deploy option, and audit support.; AegisAI's 211 forks at $0 = exact same TAM at $99/mo = ~$250K MRR floor before sales motion

## Market signal

EU AI Act Article 50 transparency obligations enforce Aug 2, 2026 (Article 50(2) synthetic-content watermarking delayed to Dec 2, 2026 for pre-August systems only); confirmed by EU Commission guidelines published May 8, 2026

Source: EU Commission AI Act guidelines (digital-strategy.ec.europa.eu/ai-act)

Signal date: 2026-08-02

## Full page

[Explore the complete Cohesa page on saascode.ai](https://saascode.ai/genesis/cohesa).
