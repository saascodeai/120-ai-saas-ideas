---
name: "Sitescribe"
slug: "sitescribe"
category: "Construction & Field Service Operations"
tags:
  - "construction"
  - "field-service"
buyer:
  name: "The owner or operations lead of a 10-100 employee trade shop or small general contractor already running on a field-service platform — the person who pays for that system and personally absorbs the cost of a field that won't feed it data."
why_now: "This was impractical to build until very recently, and the pieces lined up at once. **The voice stack went commodity.** Reliable, multilingual speech-to-text is now a pay-as-you-go utility rather than a research project — sub-$1/hr, 100+ languages, with the security certifications a business buyer expects (Source: transcription API pricing — confirmed). The cost floor that used to make per-minute field ingestion uneconomic is gone, and the model consensus across runs is that this is genuinely commodity now, not a one-vendor anomaly. **The no-app distribution pattern was proven in the open.** An open-source release in April 2026 demonstrated the SMS-based, no-install distribution path working in practice — meaning the hardest adoption assumption (that you can reach field workers without an app-install funnel) has a public proof, not just a hypothesis (Source: open-source project, Apache-2.0 — strong). **The category is forming but the SMB seat is empty.** A voice-first multilingual field tool launched in this exact space in late 2025, integrating the major field-service platforms — the category is real and being validated. Enterprise site-walk documentation sits at $1,000/site/month with no SMS-first path. The SMB band beneath it is unoccupied (Source: competitor pricing — confirmed). The window matters because a major field-service platform made a board-level AI move in early 2026, which puts a rough 12-18 month clock on the single-platform slice of this wedge. An early mover accumulates trade-vocabulary depth and cross-platform coverage before the incumbents react — and the part of the wedge that survives their reaction is the part that doesn't depend on any one platform."
market_signal:
  summary: "Voice-first multilingual field tool live in this category, free-to-start, integrating the major field-service platforms"
  source: "Competitor product (Conkoa, launched Nov 2025)"
  date: "2025-11"
price_band: "$49/mo solo ($59 with translation) → $149/mo small team (5 trucks) → $399/mo (15 trucks) → $899/mo (50 trucks). Per-shop flat — never per-user (per scoring-patterns Procore-too-expensive wedge: per-seat rejected because crew headcount fluctuates)"
canonical_url: "https://saascode.ai/genesis/sitescribe"
---

# Sitescribe

An SMS-first, voice-to-field-management writer for small trade shops: a worker texts a number, speaks an update, and it lands in the shop's field-service system with a geo-tagged photo attached — no app to install.

[Read Sitescribe on SaaSCode](https://saascode.ai/genesis/sitescribe)

## The opportunity

A worker on the roof has one hand on a ladder and a phone in the other. The update that matters — demo done on the third floor, water damage at the northwest corner, two more days needed — never makes it into the shop's field-service system, because logging it means opening an app, finding the work order, and typing on a jobsite. So it gets shouted to the foreman, or it gets lost, and the office reconstructs the day from memory. The structured record the back office needs and the friction the field will tolerate are at war, and the field always wins.

## Why now

This was impractical to build until very recently, and the pieces lined up at once. **The voice stack went commodity.** Reliable, multilingual speech-to-text is now a pay-as-you-go utility rather than a research project — sub-$1/hr, 100+ languages, with the security certifications a business buyer expects (Source: transcription API pricing — confirmed). The cost floor that used to make per-minute field ingestion uneconomic is gone, and the model consensus across runs is that this is genuinely commodity now, not a one-vendor anomaly. **The no-app distribution pattern was proven in the open.** An open-source release in April 2026 demonstrated the SMS-based, no-install distribution path working in practice — meaning the hardest adoption assumption (that you can reach field workers without an app-install funnel) has a public proof, not just a hypothesis (Source: open-source project, Apache-2.0 — strong). **The category is forming but the SMB seat is empty.** A voice-first multilingual field tool launched in this exact space in late 2025, integrating the major field-service platforms — the category is real and being validated. Enterprise site-walk documentation sits at $1,000/site/month with no SMS-first path. The SMB band beneath it is unoccupied (Source: competitor pricing — confirmed). The window matters because a major field-service platform made a board-level AI move in early 2026, which puts a rough 12-18 month clock on the single-platform slice of this wedge. An early mover accumulates trade-vocabulary depth and cross-platform coverage before the incumbents react — and the part of the wedge that survives their reaction is the part that doesn't depend on any one platform.

## Who buys

The owner or operations lead of a 10-100 employee trade shop or small general contractor already running on a field-service platform — the person who pays for that system and personally absorbs the cost of a field that won't feed it data.

## Product direction

Voice-to-Procore (and ServiceTitan, Jobber, Housecall Pro) field-data writer for SMB GCs and trade shops 10-100 employees. Worker on the roof speaks a one-line update ("third floor demo done, found water damage at NW corner, sending photo, 2 more days needed"); Sitescribe writes to the right Procore work order, attaches the geo-tagged photo, updates the punch list line item, marks the schedule with the +2 day delay, and texts the GC. The field worker never opens an app. Distribution channel: SMS-first, no app install — the foreman texts a number, the worker speaks back, period.

- A field-data capture channel the field will actually use, because it asks for nothing the worker doesn't already do (text a number, talk)
- A cross-platform writer that stays useful even when a shop switches field-service systems — switching cost that runs in the customer's favor, not the incumbent's
- A construction-and-trades vocabulary corpus that compounds with every call and is hard for a generalist voice tool to match
- A wedge that holds after platform incumbents ship their own voice layers, because no single platform can route into a competitor's system

## Proposed price band

$49/mo solo ($59 with translation) → $149/mo small team (5 trucks) → $399/mo (15 trucks) → $899/mo (50 trucks). Per-shop flat — never per-user (per scoring-patterns Procore-too-expensive wedge: per-seat rejected because crew headcount fluctuates)

## Market signal

Voice-first multilingual field tool live in this category, free-to-start, integrating the major field-service platforms

Source: Competitor product (Conkoa, launched Nov 2025)

Signal date: 2025-11

## Full page

[Explore the complete Sitescribe page on saascode.ai](https://saascode.ai/genesis/sitescribe).
