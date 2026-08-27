---
name: "PHIQuery"
slug: "phiquery"
category: "Analytics, BI & Data"
tags:
  - "analytics"
  - "business-intelligence"
  - "data"
buyer:
  name: "healthcare data, security, privacy, or analytics-governance owner accountable for agent access to warehouses"
why_now: "The HHS HIPAA Security Rule NPRM published December 27, 2024 calls for a written technology asset inventory covering tools that create, receive, maintain, or transmit ePHI, including AI tools"
market_signal:
  summary: "The HIPAA Security Rule NPRM calls for a written technology asset inventory that includes AI tools handling ePHI"
  source: "HHS HIPAA Security Rule NPRM, Dec 27 2024"
  date: "2024-12-27"
price_band: "$1.5K–$8K/month"
canonical_url: "https://saascode.ai/genesis/phiquery"
---

# PHIQuery

> A healthcare data gateway that governs agent-originated queries at column and purpose level while building an inventory and audit record from observed traffic.

[View the live Genesis record on saascode.ai](https://saascode.ai/genesis/phiquery)

## 1. The opportunity

Healthcare organizations are giving analytics agents access to warehouses whose permissions were designed for human roles and static applications. A role-level query grant can be valid while the agent's purpose, touched ePHI fields, downstream recipient, and model remain invisible. The opening is a governance boundary that makes every agent query explainable and turns observed activity into the AI-tool inventory compliance teams need. The buyer is not being sold a generic database proxy; they are being sold the ability to let agents answer questions without creating an ungoverned shadow access layer.

## 2. Why now

A proposed federal inventory obligation and a documented wave of agentic warehouse access appeared close enough together to expose the gap. The HHS HIPAA Security Rule NPRM published December 27, 2024 calls for a written technology asset inventory covering tools that create, receive, maintain, or transmit ePHI, including AI tools, and proposes upgrading safeguards described in the input from addressable to mandatory (a cited market source). Because this remains a proposed rule, its final obligations and timing must not be assumed. Separately, ClickHouse published a February 2026 agentic-analytics pattern that gives agents role-level SELECT access to a marts schema without the column-level purpose record or decision-granular agent-caller trail described here (a cited market source). Immuta launched agentic data-access guidance in May 2026 and validates buyer demand, but its cited enterprise reference is $96,000 per year and the source scan did not find an NPRM-shaped AI inventory output. The agent access is arriving now; the healthcare-specific evidence layer has not caught up.

## 3. How it's solved today

Today a healthcare analytics agent inherits a database role, queries approved schemas, and leaves evidence across the warehouse, model platform, identity provider, and application. Security can show which credential connected; data teams can show which query ran; and the agent application may retain a prompt or stated purpose. Those facts are rarely one decision record. Column sensitivity may live in a catalog, permitted purpose in policy documents, and the inventory of AI tools in a manually maintained spreadsheet. When audit or incident review begins, the organization reconstructs which model touched which protected fields and whether the use matched the declared job.

## 4. The differential angle

The non-obvious asset is the customer's evolving map from warehouse columns to ePHI categories, purposes, and control decisions. The proxy itself can be copied; the accumulated interpretation of each customer's data and the continuous decision history cannot be recreated instantly. Once that record supports audits and the AI-tool inventory, switching means preserving both policy continuity and historical proof. The product's durable value is not blocking queries. It is making purpose, protected fields, model identity, recipient, and outcome one authoritative event every time an agent asks for data.

## 5. Who pays, and why

The buyer is the healthcare data, security, privacy, or analytics-governance owner accountable for warehouses containing ePHI. This person wants the productivity of natural-language analytics without turning broad database roles into invisible clinical-data access. The buyer is the operator accountable for this workflow at an organization outside the dominant vendor ecosystems. The willingness-to-pay case is lower manual inventory work, faster audit reconstruction, and the ability to govern more agent use without granting undifferentiated access.

**Buyer psychology:** this buyer is not trying to stop analytics. They are trying to avoid being surprised by a model, tool, or purpose they cannot account for. They need controls that explain decisions in healthcare language, preserve uncertainty, and do not pretend a technically valid query is automatically a permitted use. Trust comes from accurate denial, visible overrides, and an inventory built from observed traffic rather than self-report alone.

## 6. Domain constraints & messy reality

Healthcare purpose is contextual. The same field may be appropriate for treatment, operations, research, or payment under different conditions, and a query can infer protected information even when individual columns appear harmless. Views, joins, derived features, temporary tables, cached results, and downstream exports complicate column-level control. The NPRM is not final law, so the product must separate current obligations from proposed requirements. One of two assumed interfaces remains unverified in the source record. Existing warehouse roles, emergency access, service accounts, model changes, and ambiguous natural-language intent create edges where a confident allow or deny can be wrong. The audit record itself contains sensitive operational metadata and must be governed accordingly.

## 7. What "working" looks like

The product is working when every agent-originated query reaches a decision that identifies the calling tool and model, stated purpose, protected columns or derived data involved, recipient, policy version, and actual outcome. Permitted questions should remain useful; denied questions should explain the conflict and route legitimate exceptions; and observed traffic should keep the AI-tool inventory current. A reviewer should be able to trace a sampled answer without stitching together warehouse, model, and identity logs. If data can leave through an unobserved path, or if a purpose label is accepted without meaningful enforcement, it is not working.

## 8. Adjacent variants

The idea graph separates several parts of the opportunity. **Mcphealth** concentrates on a healthcare purpose-of-use language. **WarrantQuery** moves toward the query-broker substrate, while **WarrantCanon** deepens the rule corpus that decides access. **Tracewell** shares the audit primitive on another regulated surface. PHIQuery is the healthcare analytics expression: govern the query at the boundary and turn that same observed decision stream into the inventory and evidence record the organization can use.

## 9. Open questions to resolve before you build

- **The current obligation.** Separate enforceable HIPAA requirements from NPRM proposals and decide how the product communicates regulatory change without presenting draft rules as final law.
- **The first warehouse and agent.** Choose one environment where caller identity, query text, result handling, and denial semantics can be observed reliably.
- **Purpose truth.** Determine who declares purpose, how it is validated, when human approval is required, and how emergency or mixed-purpose queries are represented.
- **Protected-data mapping.** Decide how columns, views, joins, inferred attributes, and derived outputs become an explainable ePHI classification that customers can review.
- **Inventory scope.** Define when observed traffic constitutes an AI tool, how model and application versions are tracked, and how dormant or out-of-band tools remain visible.
- **Evidence continuity.** Establish retention, export, corrections, privacy, and switching requirements for a decision ledger that may itself become part of the compliance record.

## 10. How to use this with your AI

This is a direction brief, not a build plan, security design, or HIPAA determination. When you take it to your AI assistant, do not let it jump straight to query parsers or warehouse architecture. First have it restate the healthcare buyer, the agent-access gap, and the difference between a database permission and a purpose-of-use decision. Then work through the open questions in section 9 — current obligation, first environment, purpose truth, protected-data mapping, and inventory scope — before any code or schema. The value here is the joined query decision and observed inventory; the implementation and compliance judgments are yours to own.
