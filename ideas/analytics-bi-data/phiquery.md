---
name: "PHIQuery"
slug: "phiquery"
category: "Analytics, BI & Data"
tags:
  - "analytics"
  - "business-intelligence"
  - "data"
buyer:
  name: "The healthcare data, security, privacy, or analytics-governance owner accountable for agent access to warehouses containing electronic protected health information."
why_now: "A proposed federal inventory obligation and a documented wave of agentic warehouse access appeared close enough together to expose the gap. The HHS HIPAA Security Rule NPRM published December 27, 2024 calls for a written technology asset inventory covering tools that create, receive, maintain, or transmit ePHI, including AI tools, and proposes upgrading safeguards described in the input from addressable to mandatory ([HHS NPRM](https://www.hhs.gov/hipaa/for-professionals/security/hipaa-security-rule-nprm)). Because this remains a proposed rule, its final obligations and timing must not be assumed. Separately, ClickHouse published a February 2026 agentic-analytics pattern that gives agents role-level SELECT access to a marts schema without the column-level purpose record or decision-granular agent-caller trail described here ([ClickHouse](https://clickhouse.com/blog/how-to-set-up-clickhouse-for-agentic-analytics)). Immuta launched agentic data-access guidance in May 2026 and validates buyer demand, but its cited enterprise reference is $96,000 per year and the source scan did not find an NPRM-shaped AI inventory output. The agent access is arriving now; the healthcare-specific evidence layer has not caught up."
market_signal:
  summary: "The HIPAA Security Rule NPRM calls for a written technology asset inventory that includes AI tools handling ePHI"
  source: "HHS HIPAA Security Rule NPRM, Dec 27 2024"
  date: "2024-12-27"
price_band: "$1.5K–$8K/mo flat tier + per-audited-query metered since agent query volume is 1,000–100,000x/day; enterprise $50K+/yr (DeepSeek's financial-services anchor scaled to health-system)"
canonical_url: "https://saascode.ai/genesis/phiquery"
---

# PHIQuery

A healthcare data gateway that governs agent-originated queries at column and purpose level while building an inventory and audit record from observed traffic.

[Read PHIQuery on SaaSCode](https://saascode.ai/genesis/phiquery)

## The opportunity

Healthcare organizations are giving analytics agents access to warehouses whose permissions were designed for human roles and static applications. A role-level query grant can be valid while the agent's purpose, touched ePHI fields, downstream recipient, and model remain invisible. The opening is a governance boundary that makes every agent query explainable and turns observed activity into the AI-tool inventory compliance teams need.

## Why now

A proposed federal inventory obligation and a documented wave of agentic warehouse access appeared close enough together to expose the gap. The HHS HIPAA Security Rule NPRM published December 27, 2024 calls for a written technology asset inventory covering tools that create, receive, maintain, or transmit ePHI, including AI tools, and proposes upgrading safeguards described in the input from addressable to mandatory ([HHS NPRM](https://www.hhs.gov/hipaa/for-professionals/security/hipaa-security-rule-nprm)). Because this remains a proposed rule, its final obligations and timing must not be assumed. Separately, ClickHouse published a February 2026 agentic-analytics pattern that gives agents role-level SELECT access to a marts schema without the column-level purpose record or decision-granular agent-caller trail described here ([ClickHouse](https://clickhouse.com/blog/how-to-set-up-clickhouse-for-agentic-analytics)). Immuta launched agentic data-access guidance in May 2026 and validates buyer demand, but its cited enterprise reference is $96,000 per year and the source scan did not find an NPRM-shaped AI inventory output. The agent access is arriving now; the healthcare-specific evidence layer has not caught up.

## Who buys

The healthcare data, security, privacy, or analytics-governance owner accountable for agent access to warehouses containing electronic protected health information.

## Product direction

A governance + audit gateway that sits between any agentic-analytics tool (ClickHouse Agents, Cube, a Claude/MCP data agent) and a healthcare org's warehouse, enforcing column-level + purpose-of-use access on every agent-originated query and emitting a HIPAA-2026-shaped decision-level audit record: which ePHI columns were touched, by which model, for what stated purpose, returned to whom. Ships an auditor-facing "AI tool inventory" register that auto-populates from observed agent traffic.

- Purpose-aware decisions for agent queries below the coarse database-role level
- An observed inventory of AI tools that touch protected healthcare data
- A continuous audit history tying model, purpose, columns, recipient, and outcome together

## Proposed price band

$1.5K–$8K/mo flat tier + per-audited-query metered since agent query volume is 1,000–100,000x/day; enterprise $50K+/yr (DeepSeek's financial-services anchor scaled to health-system)

## Market signal

The HIPAA Security Rule NPRM calls for a written technology asset inventory that includes AI tools handling ePHI

Source: HHS HIPAA Security Rule NPRM, Dec 27 2024

Signal date: 2024-12-27

## Full page

[Explore the complete PHIQuery page on saascode.ai](https://saascode.ai/genesis/phiquery).
