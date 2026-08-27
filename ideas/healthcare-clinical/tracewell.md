---
name: "Tracewell"
slug: "tracewell"
category: "Healthcare & Clinical"
tags:
  - "healthcare"
  - "clinical"
buyer:
  name: "The health-system compliance or risk owner accountable for clinical AI use and for producing defensible evidence when an interaction is questioned."
why_now: "Enterprise AI security has become a funded category, while the healthcare-specific evidence gap remains open. WitnessAI announced $58 million in funding in January 2026, holds SOC 2 Type II certification, and appears in the input research with enterprise plans starting around $3,000 per month plus prompt-based usage; its public positioning spans enterprise controls such as PCI DSS, SOX, GDPR, audit logging, and data-loss prevention rather than a clinician-bound clinical evidence chain ([WitnessAI](https://witness.ai)). Independent open-source activity points in the same direction: an unrelated package called witness-ai offers hash-chained AI receipts, evidence that the receipt pattern is attracting demand beyond one vendor ([PyPI](https://pypi.org/project/witness-ai/)). The underlying tamper-evident infrastructure is mature as well: Sigstore Rekor v2 is open source, self-hostable, and operates a public transparency service with a stated 99.5% service objective ([Sigstore Rekor](https://github.com/sigstore/rekor)). These signals do not establish evidentiary admissibility. They establish that the raw category and technical primitives exist while the health-system artifact remains unsupplied."
market_signal:
  summary: "WitnessAI raised $58 million in January 2026 and sells enterprise AI-security plans with usage metering"
  source: "WitnessAI and AWS Marketplace"
  date: "2026-01"
price_band: "$30-80K/year platform + per-inference metered tier at $0.001-$0.005/logged event so volume scales with AI adoption; enterprise tier for >500 beds"
canonical_url: "https://saascode.ai/genesis/tracewell"
---

# Tracewell

An inference-level audit trail that binds each clinical AI interaction to human identity, model context, policy action, and downstream system effect in a tamper-evident record.

[Read Tracewell on SaaSCode](https://saascode.ai/genesis/tracewell)

## The opportunity

Health systems can often prove that a clinician accessed an application, but not exactly what a clinical AI received, returned, and caused during that session. Network and access logs stop at the boundary where medico-legal questions begin: the prompt, response, model version, human identity, policy decision, and downstream clinical action. When an interaction is challenged, the compliance team reconstructs the most consequential evidence from systems that were never designed to preserve one coherent event.

## Why now

Enterprise AI security has become a funded category, while the healthcare-specific evidence gap remains open. WitnessAI announced $58 million in funding in January 2026, holds SOC 2 Type II certification, and appears in the input research with enterprise plans starting around $3,000 per month plus prompt-based usage; its public positioning spans enterprise controls such as PCI DSS, SOX, GDPR, audit logging, and data-loss prevention rather than a clinician-bound clinical evidence chain ([WitnessAI](https://witness.ai)). Independent open-source activity points in the same direction: an unrelated package called witness-ai offers hash-chained AI receipts, evidence that the receipt pattern is attracting demand beyond one vendor ([PyPI](https://pypi.org/project/witness-ai/)). The underlying tamper-evident infrastructure is mature as well: Sigstore Rekor v2 is open source, self-hostable, and operates a public transparency service with a stated 99.5% service objective ([Sigstore Rekor](https://github.com/sigstore/rekor)). These signals do not establish evidentiary admissibility. They establish that the raw category and technical primitives exist while the health-system artifact remains unsupplied.

## Who buys

The health-system compliance or risk owner accountable for clinical AI use and for producing defensible evidence when an interaction is questioned.

## Product direction

An **inference-level AI audit-trail layer** for health systems that sits behind their existing identity provider (Epic, Okta, Microsoft Entra) and captures a tamper-evident record of *every* clinical AI interaction — prompt, response, model + version, the human identity behind it, the policy action taken, and the downstream EHR/system calls that resulted. It is NOT a discovery scanner and NOT a model gateway; it is the **flight recorder + immutable evidence store** that produces the one artifact no SIEM or HIPAA audit tool emits today: a per-interaction, court-admissible AI inference log keyed to a real clinician identity.

- One attributable record from clinician identity through model output to downstream action
- Tamper-evident continuity for medico-legal and internal review
- A healthcare-specific evidence layer beyond network, access, and generic model logs

## Proposed price band

$30-80K/year platform + per-inference metered tier at $0.001-$0.005/logged event so volume scales with AI adoption; enterprise tier for >500 beds

## Market signal

WitnessAI raised $58 million in January 2026 and sells enterprise AI-security plans with usage metering

Source: WitnessAI and AWS Marketplace

Signal date: 2026-01

## Full page

[Explore the complete Tracewell page on saascode.ai](https://saascode.ai/genesis/tracewell).
