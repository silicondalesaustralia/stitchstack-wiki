---
title: Products & entitlements
nav_order: 54
parent: Output & org
---

Product plans gate navigation and routes (`src/lib/products/entitlements`).

## Plan patterns

| Plan style | UX |
|------------|----|
| **Full** product plan | Simplified customer sidebar: Setup, Dashboard, Connections, Settings. Channel hubs remain for platform admins. |
| **Single SKU** (e.g. `gmc-titles`) | Limited routes (e.g. Merchant Center Titles only) |
| **Partner** (e.g. `vendl-partner-free`) | Slim partner sidebar (Setup, Overview, GA4, Search Console) |
| Non-full gated | Locked items with upgrade CTA → `/settings?upgrade=full` |

Exact plan ids and route allowlists live in entitlements modules — treat this page as behavioural overview, not a billing contract.

## Pricing (public)

Marketing site proposes Business ~ A$199 / month per site; agency multi-client pricing TBD. Confirm live terms at [stitchstack.app](https://stitchstack.app).

## Related

- [Agency](Agency)
- [Settings](Settings)
