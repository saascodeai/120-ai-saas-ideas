---
name: "Sbomdrift"
slug: "sbomdrift"
category: "Devtools & Engineering Infrastructure"
tags:
  - "devtools"
  - "engineering-infrastructure"
buyer:
  name: "The enterprise open-source steward or product-security owner responsible for SBOM provenance and Cyber Resilience Act vulnerability evidence, although budget ownership for this emerging role still needs validation."
why_now: "AI coding behavior and European vulnerability-reporting obligations shifted in the same window. The input research confirms September 11, 2026 as the Article 14 deadline under the EU Cyber Resilience Act, creating an imminent need for organizations to connect vulnerability handling to credible product evidence. At the same time, two open-source projects published in 2026 show that AI-session provenance is now capturable: LineageLens, released in April, records edits across several coding assistants but does not produce SBOM, vulnerability, or CRA attestations ([LineageLens](https://github.com/karnati-praveen/lineagelens)); ForgeProof, released in February, signs provenance receipts for AI commits but focuses on code authorship rather than dependency-level regulatory evidence ([ForgeProof](https://github.com/bxrist/forgeproof)). A separate package generates CRA evidence from existing SBOMs without capturing the AI session that changed them. SPDX 3.0.1 also includes a published AI profile, confirming that standardized AI metadata is entering the software-supply-chain vocabulary ([SPDX](https://spdx.github.io/spdx-spec/v3.0.1/model/AI/AI/)). The missing product is the bridge from session-level dependency change to the signed evidence the compliance workflow consumes."
market_signal:
  summary: "CRA Article 14 carries a confirmed September 11, 2026 deadline"
  source: "EU Cyber Resilience Act sources cited in market research"
  date: "2026-09-11"
price_band: "Price — per-signed-attestation tier: $0.50–$2.00 per signed SBOM attestation + $999–$4,000/mo monitoring tier"
canonical_url: "https://saascode.ai/genesis/sbomdrift"
---

# Sbomdrift

A provenance-capture layer that links AI coding sessions to dependency changes, vulnerability context, and signed Cyber Resilience Act evidence.

[Read Sbomdrift on SaaSCode](https://saascode.ai/genesis/sbomdrift)

## The opportunity

An ordinary SBOM can list the dependency in the product, but it cannot explain which AI coding session introduced it, under what prompt, or what was known about it at that moment. That gap matters when an enterprise open-source steward must move from inventory to vulnerability evidence and regulatory reporting. Without capture at the session boundary, the team reconstructs provenance later from commits and model histories that were never designed to line up.

## Why now

AI coding behavior and European vulnerability-reporting obligations shifted in the same window. The input research confirms September 11, 2026 as the Article 14 deadline under the EU Cyber Resilience Act, creating an imminent need for organizations to connect vulnerability handling to credible product evidence. At the same time, two open-source projects published in 2026 show that AI-session provenance is now capturable: LineageLens, released in April, records edits across several coding assistants but does not produce SBOM, vulnerability, or CRA attestations ([LineageLens](https://github.com/karnati-praveen/lineagelens)); ForgeProof, released in February, signs provenance receipts for AI commits but focuses on code authorship rather than dependency-level regulatory evidence ([ForgeProof](https://github.com/bxrist/forgeproof)). A separate package generates CRA evidence from existing SBOMs without capturing the AI session that changed them. SPDX 3.0.1 also includes a published AI profile, confirming that standardized AI metadata is entering the software-supply-chain vocabulary ([SPDX](https://spdx.github.io/spdx-spec/v3.0.1/model/AI/AI/)). The missing product is the bridge from session-level dependency change to the signed evidence the compliance workflow consumes.

## Who buys

The enterprise open-source steward or product-security owner responsible for SBOM provenance and Cyber Resilience Act vulnerability evidence, although budget ownership for this emerging role still needs validation.

## Product direction

A SBOM-provenance capture layer that instruments AI coding sessions (Claude Code, Codex, Cursor) and records, per dependency added, WHICH agent introduced it, in which session, and against which prompt — then maps each AI-introduced dependency to known CVEs (OSV/Grype) and emits a CRA-Article-14-shaped, signed attestation that an enterprise's "open-source steward" can hand to procurement/ENISA. It's the *capture* layer (AI-session → dependency-delta → provenance record), distinct from the *submission* rail and the *security scan*.

- Dependency provenance tied to the AI session and actor that introduced the change
- A continuous path from dependency delta through known vulnerability context to signed evidence
- An attribution history that ordinary post-build SBOM generation cannot reconstruct

## Proposed price band

Price — per-signed-attestation tier: $0.50–$2.00 per signed SBOM attestation + $999–$4,000/mo monitoring tier

## Market signal

CRA Article 14 carries a confirmed September 11, 2026 deadline

Source: EU Cyber Resilience Act sources cited in market research

Signal date: 2026-09-11

## Full page

[Explore the complete Sbomdrift page on saascode.ai](https://saascode.ai/genesis/sbomdrift).
