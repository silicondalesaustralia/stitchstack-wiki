---
title: Conversion pushback
nav_order: 24
parent: Core
---

Send matched, deduplicated conversion events from StitchStack back into advertising platforms so their optimisers learn from richer first-party outcomes.

## Supported paths (primary)

| Platform | Mechanism | Settings |
|----------|-----------|----------|
| Google Ads | Offline / enhanced conversion uploads to conversion actions | `/settings/attribution?tab=google-ads` |
| Meta Ads | Conversions API (CAPI) | `/settings/attribution?tab=meta` |

Other paid platforms with a conversions API can be extended; product marketing lists broad “any platform with a conversions API” intent — check Connections / attribution settings for what is live on your org.

## Pipeline (conceptual)

1. Capture click IDs and identity on site ([tracking pixel](Tracking-Pixel))
2. Record commerce / lead outcomes
3. Match + dedupe eligible events
4. Upload with conversion value / time
5. Optional refund / adjustment triggers for Google

Core code lives under `src/lib/attribution-pushback/` and platform upload helpers (`google-ads-conversion-upload`, `meta-ads-conversion-upload`).

## Prerequisites

- Connected ad account with upload permissions
- Conversion action / dataset configured
- Identifiers available (gclid / fbclid / enhanced match fields) within platform windows
- Consent and eligibility rules respected

Pushback improves signal quality; it does **not** guarantee ROAS lifts.

## Related

- [Attribution](Attribution)
- [Tracking pixel](Tracking-Pixel)
- [Connections — Google Ads](Connections-Google-Ads)
- [Connections — Meta Ads](Connections-Meta-Ads)
