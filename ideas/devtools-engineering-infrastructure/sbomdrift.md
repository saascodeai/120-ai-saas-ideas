---
name: "Sbomdrift"
slug: "sbomdrift"
category: "Devtools & Engineering Infrastructure"
tags:
  - "devtools"
  - "engineering-infrastructure"
buyer:
  name: "enterprise open-source steward or product-security owner responsible for SBOM provenance and Cyber Resilience Act"
why_now: "The input research confirms September 11, 2026 as the Article 14 deadline under the EU Cyber Resilience Act, creating an imminent need for organizations to connect vulnerability handling to credible product evidence"
market_signal:
  summary: "CRA Article 14 carries a confirmed September 11, 2026 deadline"
  source: "EU Cyber Resilience Act sources cited in market research"
  date: "2026-09-11"
price_band: "$999–$4,000/month"
canonical_url: "https://saascode.ai/genesis/sbomdrift"
---

# Sbomdrift

> A provenance-capture layer that links AI coding sessions to dependency changes, vulnerability context, and signed Cyber Resilience Act evidence.

[View the live Genesis record on saascode.ai](https://saascode.ai/genesis/sbomdrift)

## 1. The opportunity

An ordinary SBOM can list the dependency in the product, but it cannot explain which AI coding session introduced it, under what prompt, or what was known about it at that moment. That gap matters when an enterprise open-source steward must move from inventory to vulnerability evidence and regulatory reporting. The opening is a capture layer that watches dependency changes at the AI-session boundary, binds them to provenance, and carries them forward into signed evidence. The product does not replace the SBOM scanner or submission rail; it supplies the missing origin story those downstream systems cannot reconstruct.

## 2. Why now

AI coding behavior and European vulnerability-reporting obligations shifted in the same window. The input research confirms September 11, 2026 as the Article 14 deadline under the EU Cyber Resilience Act, creating an imminent need for organizations to connect vulnerability handling to credible product evidence. At the same time, two open-source projects published in 2026 show that AI-session provenance is now capturable: LineageLens, released in April, records edits across several coding assistants but does not produce SBOM, vulnerability, or CRA attestations (an open-source implementation); ForgeProof, released in February, signs provenance receipts for AI commits but focuses on code authorship rather than dependency-level regulatory evidence (an open-source implementation). A separate package generates CRA evidence from existing SBOMs without capturing the AI session that changed them. SPDX 3.0.1 also includes a published AI profile, confirming that standardized AI metadata is entering the software-supply-chain vocabulary (an open-source implementation). The missing product is the bridge from session-level dependency change to the signed evidence the compliance workflow consumes.

## 3. How it's solved today

Today the build or security pipeline generates an SBOM from the resulting codebase, scans listed packages for known vulnerabilities, and hands the artifact into procurement or compliance. If a dependency appears unexpectedly, the team searches commits, pull requests, lockfile diffs, and perhaps assistant histories to determine why it entered. Those systems answer different questions and often retain data on different timelines. The SBOM knows the component but not the AI actor; the coding trace knows a conversation but not the final dependency delta; the vulnerability scanner knows the CVE but not the introduction event. Provenance is reconstructed after the fact.

## 4. The differential angle

The non-obvious value is capture at the moment the dependency changes. The provenance chain binds the agent, session, prompt context, code delta, package identity, and later vulnerability status into one evolving record. That makes the signed artifact more than a reformatted SBOM: it can explain how the component arrived and what evidence existed around it. Instrumentation depth compounds across coding assistants and workflows, while every retained record strengthens continuity with procurement and regulatory reviewers. A downstream scanner can add fields, but it cannot retroactively recover session attribution it never observed.

## 5. Who pays, and why

The buyer is the enterprise open-source steward or product-security owner responsible for SBOM quality and CRA vulnerability evidence. The role is named, but its budget authority is still emerging, which is one of the idea's main commercial unknowns. The willingness to pay depends on whether session-level provenance materially reduces investigation, procurement friction, or Article 14 evidence work — not on a fixed pricing model. The buyer needs to see that a better origin record changes an obligation they already own.

**Buyer psychology:** this buyer is tired of artifacts that are technically complete but operationally unhelpful. A package name and version do not answer who introduced it or why. The product should make provenance precise without turning every AI coding interaction into surveillance theater: capture the facts needed for software stewardship and leave the rest outside the claim.

## 6. Domain constraints & messy reality

Attribution is not causation. An AI assistant can suggest a dependency a human later adds, modify a lockfile indirectly, or operate through an extension surface that exposes incomplete session context. Prompts may contain sensitive code or business information that should not enter a compliance artifact. Dependency identity changes across ecosystems, transitive packages can appear without an explicit agent choice, and vulnerability status evolves after release. Coding-assistant instrumentation surfaces can change or disappear. The product must separate observed session facts, inferred attribution, and later CVE mapping, while ensuring that a signed receipt does not convert uncertainty into false provenance.

## 7. What "working" looks like

The product is working when a steward can select any AI-introduced dependency and retrieve a traceable chain from the observed session and dependency delta to the current SBOM identity, known vulnerability context, and signed evidence record. The artifact should make confidence and missing links visible, update when vulnerability knowledge changes, and feed downstream procurement or CRA workflows without pretending to be the submission system itself. If the system merely annotates an SBOM with the name of a coding tool, or cannot distinguish direct from transitive introduction, it is not working.

## 8. Adjacent variants

The surrounding opportunity graph is unusually clear. **Sbomrelay** is the downstream submission rail that can consume captured provenance. **Vibescan** occupies the security-scanning side, while **OAuthPilfer** shares the pattern of signed evidence for a regulatory workflow. **Boundedwrite** supplies a neighboring schema for attributable agent actions. Sbomdrift stays upstream: observe the dependency change while the session is still knowable, then let those adjacent systems scan, package, or submit the evidence.

## 9. Open questions to resolve before you build

- **What Article 14 requires.** Map the actual vulnerability-reporting and evidence obligations with qualified interpretation, and define where a provenance record helps without claiming to satisfy the regulation by itself.
- **The attribution model.** Decide what proves an agent introduced a dependency, how human confirmation and indirect lockfile changes are represented, and when attribution must remain unknown.
- **Session privacy.** Establish which prompt and session facts are retained, hashed, redacted, or omitted, and who can access the original context.
- **The first coding surface.** Choose which assistant and package ecosystem expose enough reliable events to validate the capture mechanism before attempting broad harness coverage.
- **Vulnerability evolution.** Determine how newly discovered CVEs update old provenance records without rewriting the signed historical fact of what was known at introduction time.
- **The budget owner.** Validate whether the purchase belongs to the open-source steward, product security, legal, compliance, or procurement, and which handoff in the current SBOM workflow creates urgency.

## 10. How to use this with your AI

This is a direction brief, not a build spec or regulatory determination. When you take it to your AI assistant, do not let it jump straight to architecture. First have it restate the steward, the missing session provenance, and the distinction between capture, scanning, and submission. Then work through the open questions in section 9 — define the legal use, attribution standard, privacy boundary, and buyer before any code or schema. The value here is the opportunity and the captured origin story; the build and compliance judgments are yours to own.
