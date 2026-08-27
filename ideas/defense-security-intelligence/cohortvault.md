---
name: "Cohortvault"
slug: "cohortvault"
category: "Defense, Security & Intelligence"
tags:
  - "defense"
  - "security"
  - "intelligence"
buyer:
  name: "security, platform, compliance, or program leader at a DoD contractor deploying agents in a defined CUI or"
why_now: "Two open AgentArmor repositories validate an eight-layer control pattern but are early and limited to one implementation language"
market_signal:
  summary: "Two open AgentArmor implementations were confirmed with eight-layer agent-security framing"
  source: "GitHub research supplied to market research"
  date: "2026-04"
price_band: "$500–$5,000/month"
canonical_url: "https://saascode.ai/genesis/cohortvault"
---

# Cohortvault

> A deployable agent-security control and evidence layer for defense contractors that mediates tool use, credentials, data boundaries, approvals, telemetry, incidents, and control mappings within an authorized environment.

[View the live Genesis record on saascode.ai](https://saascode.ai/genesis/cohortvault)

## 1. The opportunity

Defense contractors deploying agents need more than prompt-injection filtering: tool permissions, credential rotation, data boundaries, approvals, telemetry, incident response, and contract evidence must work together. Open-source agent-security controls and enterprise or sovereign vendors validate the category, but an OSS license does not make software cleared and a FedRAMP- or CMMC-readiness export is not authorization. Cohortvault's credible wedge is a deployable control layer inside the customer's approved environment, with observed evidence mapped to the actual system boundary and reviewer-owned control decisions.

## 2. Why now

Two open AgentArmor repositories validate an eight-layer control pattern but are early and limited to one implementation language. Lakera validates SaaS protection without community-tier self-hosting. Rilian and Caspian validate sovereign and air-gapped demand at enterprise positioning. More than eighty thousand contractors were reported to face CMMC deadlines. No mid-market agent-security layer purpose-built for CMMC-scoped contractors was identified, but the source's low monthly managed-service price and FedRAMP-ready label are not observed or authorized outcomes.

## 3. How it's solved today

Contractors combine model and application controls, identity systems, secrets management, network boundaries, logs, security monitoring, written procedures, CMMC evidence platforms, and manual reviews. Open libraries can filter or enforce selected agent behaviors, while enterprise platforms cover narrow SaaS protection or sovereign deployments. Program and security teams assemble evidence around the actual system, customer responsibilities, tests, and operating procedures.

## 4. The differential angle

Cohortvault registers agent identity, owner, sponsor, purpose, environment, model, tools, data classes, permissions, credential path, rate and spend limits, approvals, and expiry. An environment-local policy point evaluates every tool request and records policy version, evidence, decision, action, result, exception, and reviewer. JIT credentials are used only where upstream systems support them and are reconciled on revocation. Evidence mappings cite observed artifacts and tests, distinguishing product control, customer operation, inheritance, manual evidence, and assessor judgment.

## 5. Who pays, and why

The buyer is the security, platform, compliance, or program leader at a DoD contractor deploying agents in a defined CUI or impact-level environment. The input proposes workspace pricing but supplies no observed product price, so pricing remains discovery. The buyer pays to apply consistent runtime limits, investigate agent actions, test revocation, and reduce repeated evidence assembly without sending protected telemetry to an unapproved service.

**Buyer psychology:** the buyer wants deployable controls and evidence that fit an existing boundary. They value offline or environment-local operation, explicit responsibilities, and predictable updates. They will reject a vendor that calls itself cleared, treats a framework mapping as assessment success, or exports sensitive traces to a shared corpus.

## 6. Domain constraints & messy reality

CUI, SBU, IL2, IL4, classified information, and other program data have different boundaries and authorities. Hosting location, facility, personnel, identity, device, network, cryptography, update, support, media, backup, logging, telemetry, and incident handling all affect suitability. FedRAMP applies to defined cloud services and authorization processes; CMMC assesses contractor practices for scoped systems. Neither is created by an export. Agent logs may reproduce prompts, CUI, credentials, tool results, or vulnerabilities. Cross-customer learning can leak protected patterns and must be disabled by default unless explicitly approved and sanitized.

## 7. What "working" looks like

A contractor defines the system boundary and authority, deploys the control layer inside it, registers one agent, tests allowed and denied tool calls, rotates and revokes credentials, simulates an incident, and produces evidence whose sources and responsibilities are clear. The real downstream authority stops when revoked. It is not working if a readiness label replaces authorization, logs cross the boundary, an unsupported identity remains active, or absence of a detected attack is called security.

## 8. Adjacent variants

**Decoyops** contributes governance mediation, **Compliancekit** evidence packaging, **Compliancecore** rule mappings, **Gatekeeper** distribution, and **Mcphealth** a healthcare analog. Cohortvault owns contractor-boundary agent enforcement and evidence.

## 9. Open questions to resolve before you build

- **Information regime.** Choose one CUI or impact-level use case, system boundary, program, contract, and authorizing authority.
- **Deployment.** Define compute, network, identity, storage, logs, updates, support, media, backup, recovery, and disconnected operation.
- **Policy.** Specify agent, tool, data, action, purpose, rate, spend, credential, approval, exception, and expiry semantics.
- **Credentials.** Verify JIT support, least privilege, rotation, revocation, reconciliation, and failure behavior per system.
- **Evidence.** Map product artifacts, customer operations, inherited controls, tests, manual evidence, gaps, and assessor decisions.
- **Telemetry.** Minimize sensitive content, keep it within boundary, set access and retention, and disable cross-customer learning by default.
- **Authorization.** Define exactly what FedRAMP, CMMC, IL, and program evidence the product can support and never claim.

## 10. How to use this with your AI

Treat this as a direction brief, not a clearance, FedRAMP authorization, CMMC result, or impact-level approval. Have your AI restate the information regime, boundary, authority, deployment, policy grammar, credential lifecycle, telemetry, incident tests, and evidence responsibilities. Review the architecture with qualified defense security personnel before selecting components or processing protected data.
