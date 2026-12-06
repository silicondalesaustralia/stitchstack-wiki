---
title: Attribution
nav_order: 21
parent: Core
---

StitchStack’s independent attribution credits outcomes across multi-touch journeys using first-party evidence — not each ad platform’s own last-click / view-through rules.

## Evidence inputs

| Source | Role |
|--------|------|
| StitchStack tracking pixel / snippet | First-party touchpoints & convert events |
| Shopify / WooCommerce orders | Outcome + optional journey / origin metadata |
| GA4 purchase / session events | Transaction IDs, channel groups, stitching |
| Ad click IDs (`gclid`, `fbclid`, …) | Paid-click matching for journeys and pushback |
| CRM / convert API (service mode) | Lead outcomes |

## Engine overview

Implemented under `src/lib/attribution-engine/`:

1. Load orders / leads, touchpoints, conversions, platform metrics
2. Normalize channels (paid, organic, email, referral, AI, Collective, …)
3. Stitch journeys
4. Apply the selected [attribution model](Attribution-Models)
5. Produce ledger rollups for dashboard, hubs, and reports

## What you see on the dashboard

- **Channel rows** — share of credited value under the selected model (counts can be fractional, e.g. 54.3 orders)
- **Unattributed** — no journey linked at all
- **Unknown** — journey present but channel unresolved
- **Platform-reported column** (when shown) — Meta/Google API conversion value for reference only

Help copy in-product explains that StitchStack click-path credit is **not** the same as Meta 7-day click / view-through conversion value.

## Totals modes

See [Source of truth](Source-of-Truth):

- **As attributed** — model credits as computed
- **Match source of truth** — scale shares so Channels + Unattributed equals Blended Net revenue (or lead count)

## Other attribution layers (historical / hub-specific)

The product also contains:

- Homepage GA4 channel grouping (storytelling / fallbacks)
- Google Ads multi-lens views (platform / GA4 / joined commerce / Woo origin)

The **touchpoint engine** is the cross-channel model used for StitchStack twin cards, channel pie, and shareable performance reports.

## Related

- [Tracking pixel](Tracking-Pixel)
- [Conversion pushback](Conversion-Pushback)
- [Reports](Reports)
