---
title: Source of truth
nav_order: 23
parent: Core
---

## Two jobs, two numbers

| Concept | Job |
|---------|-----|
| **Blended Net revenue** (or lead count) | Business total from connected commerce / CRM for the date range (after returns processed in range for ecom) |
| **Attributed distribution** | How StitchStack redistributes tracked outcomes across channels under the selected model |

These are related but not the same job. Platform-reported Meta/Google conversion value is a **third** number and is never added into the attributed pie.

## Totals control

| Mode | Behaviour |
|------|-----------|
| **As attributed** | Channel + Unattributed = model credits. May differ from Blended Net revenue when journeys are missing or bases differ (tax/shipping, marketplace, etc.). |
| **Match source of truth** | Keep each channel’s **share** from the model, apply one scale factor so Channels + Unattributed equals Blended Net revenue (or lead count). |

Match mode is for reconciliation storytelling (“the pie equals the store”). As attributed is for pure model credit.

## Common mismatches (expected)

- Phone / POS / draft orders → Unattributed
- Weak UTMs → Unknown
- Shopify Collective supplier orders → Collective channel (not pixel journeys)
- Meta click conversion value ≫ StitchStack Meta attributed revenue (platform view-through / unmatched sales)
- Adding Meta + Google **platform** conversion values will routinely exceed Shopify totals — that is platform math, not a StitchStack bug

## Related

- [Attribution](Attribution)
- [Dashboard](Dashboard)
- [Reports](Reports)
