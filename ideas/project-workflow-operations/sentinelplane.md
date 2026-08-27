---
name: "Sentinelplane"
slug: "sentinelplane"
category: "Project & Workflow Operations"
tags:
  - "project-management"
  - "workflow-operations"
buyer:
  name: "operational-risk, security-governance, or automation owner at a 1,000-plus-employee financial-services enterprise"
why_now: "The input identifies active DORA enforcement in June 2026 and a seven-year retention requirement, turning durable operational evidence into a present obligation for the financial-services buyer"
market_signal:
  summary: "DORA is identified as actively enforced in June 2026 with a seven-year evidence-retention requirement"
  source: "DORA regulatory signal in market research"
  date: "2026-06"
price_band: "$0.002–$0.25 one-time"
canonical_url: "https://saascode.ai/genesis/sentinelplane"
---

# Sentinelplane

> A policy, four-eyes approval, and signed audit control plane between enterprise agents and systems of record, with long-term evidence retention.

[View the live Genesis record on saascode.ai](https://saascode.ai/genesis/sentinelplane)

## 1. The opportunity

A financial-services enterprise can let an agent propose a consequential write, but the systems around that action rarely answer the full control question. Who or what proposed it, which policy evaluated it, which two people approved it, what actually executed, and whether that evidence remains intact years later are spread across identity, workflow, and application logs. The opening is a neutral enforcement boundary between agents and systems of record where risky actions pause for four-eyes approval and every outcome becomes signed, retained evidence. The buyer is not being sold another agent console; they are being sold one accountable chain from intent to execution.

## 2. Why now

DORA enforcement and the rapid arrival of agentic access products have made the control gap current. The input identifies active DORA enforcement in June 2026 and a seven-year retention requirement, turning durable operational evidence into a present obligation for the financial-services buyer. Meanwhile, the cited source already sells cross-application read and write capability, validating the direction of agentic workflow access while leaving enterprise-grade policy, dual approval, and signed receipts outside its stated surface (a cited market source). Teleport launched an Agentic Identity Framework in January 2026, confirming that established access vendors are moving directly into agent identity (a cited market source). Mature policy engines and tamper-evident databases also exist as categories: an open-source implementation is a graduated CNCF project used across hundreds of companies, an open-source implementation is open source with a managed permissions offering, and an open-source implementation sells an enterprise tier for immutable records (a cited market source; a cited market source; a cited market source). Each piece is real. The unoccupied position is the joined regulated workflow.

## 3. How it's solved today

Today an enterprise agent authenticates through one identity layer, calls an application or workflow system, and leaves evidence across multiple logs. Policy may live in the gateway, human approval in a ticket or chat, execution in the system of record, and long-term retention in a GRC archive. A reviewer can confirm that each component exists without proving that they describe the same action. Four-eyes control is often implemented as a local workflow exception rather than a reusable enterprise boundary. When audit arrives, the organization correlates identities, timestamps, approvals, and outcomes across systems whose retention and semantics differ.

## 4. The differential angle

The non-obvious value is the joined control event. The proposal, policy result, risk threshold, two-person approval, delegated identity, execution response, and retained signature belong to one chain rather than adjacent logs. Every policy written and every year of approval evidence deepens switching cost: removing the product interrupts both the policy corpus and the audit continuity the buyer relies on. The product does not win merely by having an immutable store or a policy engine. It wins if regulated teams treat its action record as the authoritative bridge between agent intent and system-of-record fact.

## 5. Who pays, and why

The buyer is the operational-risk, security-governance, or automation owner at a financial-services enterprise with more than 1,000 employees and DORA-related control obligations. The institution already pays for identity, policy, GRC, approvals, and evidence retention; the gap is that agent actions cross those budgets without one owner or artifact. The willingness-to-pay case is the ability to permit more automation while reducing custom control work and audit reconstruction. No reliable product-level market reference appears in the input, so pricing remains deliberately open.

**Buyer psychology:** this buyer wants to let automation move faster without becoming the person who waived separation of duties. They need a control that is strict on consequential writes and nearly invisible on low-risk ones. The product earns trust by making policy and exceptions reviewable, keeping humans meaningfully accountable, and never presenting a partial execution as a complete approved event.

## 6. Domain constraints & messy reality

The control plane sits in a high-trust, high-consequence path. Only one of five candidate interfaces was verified in the underlying research, so integration feasibility is not yet established across the promised surface. Systems of record differ on idempotency, rollback, delegated identity, and confirmation; an approved proposal may not match the eventual write; and two approvals can become ceremonial if reviewers lack context or independence. Seven-year retention magnifies privacy, key rotation, export, and correction questions. The product also overlaps a crowded agent-governance market, and GRC, observability, identity, or workflow incumbents can extend into parts of the surface. A hash chain preserves bad policy decisions just as faithfully as good ones.

## 7. What "working" looks like

The product is working when every consequential agent write can be traced as one event from attributable proposal through policy evaluation, independent approvals, delegated execution, final system response, and long-term verification. Low-risk actions should proceed under explicit policy without unnecessary queues, while threshold-crossing actions reach reviewers with enough context to make a real decision. Auditors should be able to verify the chain years later without stitching together screenshots and logs. If the product records approval but cannot prove what executed, or records execution without the policy and human decision that authorized it, it is not working.

## 8. Adjacent variants

The surrounding graph separates the problem into useful neighbors. **MeshIDLayer** supplies identity propagation and short-lived delegated authority for the action. **TrailpostKit** preserves the agent's black-box activity, while **Evidencefabric** broadens the retained evidence surface. Other nearby variants concentrate on cross-vendor provenance or human-in-the-loop governance across tool boundaries. Sentinelplane is the control-plane expression: join identity, policy, dual approval, execution, and retention at the moment an agent attempts a consequential write.

## 9. Open questions to resolve before you build

- **The regulatory claim.** Map the DORA control and retention requirements that this event chain can support, and separate helpful evidence from any claim that the product makes an organization compliant.
- **The first system of record.** Choose a consequential write surface with reliable delegated identity, approval semantics, and execution confirmation before promising a universal control plane.
- **Four-eyes integrity.** Define independence, reviewer context, conflicts, delegation, timeout, emergency override, and what prevents dual approval from becoming a rubber stamp.
- **Policy ownership.** Decide who writes and approves policy, how changes are versioned, and which policy version governs an action that remains pending while rules change.
- **Execution truth.** Establish how the approved intent is bound to the actual request and response, how retries and partial failures are represented, and when rollback is possible.
- **Seven-year evidence.** Determine retention, cryptographic verification, export, data minimization, and key-rotation requirements over a horizon longer than many vendor and application lifecycles.

## 10. How to use this with your AI

This is a direction brief, not a build spec or regulatory determination. When you take it to your AI assistant, do not let it jump straight to architecture. First have it restate the regulated buyer, the split control event, and the difference between approval evidence and execution truth. Then work through the open questions in section 9 — define the regulatory claim, first write surface, four-eyes integrity, and retention posture before any code or schema. The value here is the opportunity and the joined control chain; the build and compliance judgments are yours to own.
