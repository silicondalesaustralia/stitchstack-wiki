---
title: Meta Ads connect
nav_order: 34
parent: Connections
---

Hub: `/meta-ads`

## What it provides

- Campaign / ad set / ad metrics (spend, clicks, impressions, conversions)
- Platform conversion value, including click vs view splits when synced (`7d_click` / `1d_view` style windows stored on metric raw data)
- Dashboard Meta section with platform + StitchStack twin cards
- CAPI pushback configuration under Tracking → Meta tab

## Reading Meta numbers

| Card / column | Meaning |
|---------------|---------|
| Platform conversion value | Meta’s attributed value (can include view-through) |
| Click conversion value | Click-path window from Meta insights (when enabled) |
| StitchStack Revenue / ROAS | Touchpoint-model credit for Meta on the journey |

These will often disagree. Prefer StitchStack rows for cross-channel fairness; use Meta platform cards for in-platform optimisers.

## Related

- [Platform — Meta Ads](Platform-Meta-Ads)
- [Source of truth](Source-of-Truth)
- [Conversion pushback](Conversion-Pushback)
