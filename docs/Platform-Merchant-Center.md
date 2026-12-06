---
title: Merchant Center
nav_order: 46
parent: Platform hubs
---

Route: `/merchant-center`

## Tabs / features

| Tab | Purpose |
|-----|---------|
| **Titles** | AI title rewrite queue → review → publish to GMC supplemental title feed |
| **Feed Setup** | Map Shopify/Woo catalog → GMC primary or supplemental enrichment |
| **Products** | Feed product list + performance |
| **GMC Health** | Disapprovals / issues |
| **Identifiers** | GTIN / brand / MPN health scan and fixes |
| **Shopping Feed** | Free listing performance |

Single-SKU plan `gmc-titles` can lock the hub to Titles only.

## Two supplemental feeds (important)

| Feed | Purpose |
|------|---------|
| **Perform Title Enrichment** | Title overrides that survive primary feed refreshes |
| **Perform Feed Enrichment** | Fill missing attributes (GTIN, labels, …) without replacing the whole catalog |

There is also a **primary** Perform Product Feed mode when StitchStack replaces the native catalog feed.

## Related

- Engineer handoff: `docs/gmc-features-guide.md`
- [Commerce](Platform-Commerce)
- [Google Ads](Platform-Google-Ads)
