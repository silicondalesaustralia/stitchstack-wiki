---
title: Glossary
nav_order: 3
---

| Term | Meaning |
|------|---------|
| **StitchStack** | Product brand for the attribution + conversion intelligence app (repo / deploy: Perform). |
| **Blended** | Cross-channel store (or lead) KPIs: net revenue, ad spend, blended ROAS, P&L — not one ad platform’s report. |
| **Platform-reported** | Numbers from Meta / Google / etc. APIs (e. and.g. Meta 7-day click + 1-day view conversion value). |
| **StitchStack attributed** | Credit from the touchpoint engine under the selected model; may be fractional orders. |
| **Source of truth** | The commerce or lead total the pie can be scaled to match (`Totals → Match source of truth`). |
| **As attributed** | Pie uses model credits as-is; sum may differ from Blended Net revenue. |
| **Unattributed** | Outcomes with **no** linked journey (phone / POS / drafts with no site visit). |
| **Unknown** | Outcomes with journey data that did not resolve to a known channel (weak UTMs / labels). |
| **Touchpoint** | A captured session / click / referral event on the path to conversion. |
| **Journey** | Ordered touchpoints ending in a conversion (order or lead). |
| **Pushback** | Server-side upload of matched conversions to Google Ads, Meta CAPI, etc. |
| **Dashboard view** | Scoped set of connected accounts + layout for a site / brand / client. |
| **Mode** | `ecom` (revenue) or `service` (leads) — changes default widgets and labels. |
| **Widget / card** | A metric tile on the dashboard (`sourceKind`: `platform` or `stitchstack`). |
| **Twin cards** | Pair of platform vs StitchStack metrics on the same paid section (e.g. platform ROAS vs attributed ROAS). |
| **gclid / fbclid** | Click IDs used to match paid clicks to conversions for stitching and pushback. |
| **TACoS** | Total ad cost of sales: ad spend ÷ total revenue. |
| **Collective** | Shopify Collective supplier orders identified from Channel / tags — not pixel journeys. |
