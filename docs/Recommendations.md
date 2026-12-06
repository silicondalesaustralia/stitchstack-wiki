---
title: Recommendations
nav_order: 51
parent: Output & org
---

Route: `/recommendations`

## Purpose

AI-assisted recommendations and chat context built from dashboard + attribution snapshots (spend, gaps, GA4 reconciliation signals, channel mix).

## Notes

- Feature-flagged via `isChatAndRecommendationsUiEnabled()` — may be hidden on some deploys
- Context builders live under `src/lib/recommendations/` and `src/lib/ai/prompts/`
- Recommendations suggest actions; they do not automatically change bids or feeds (Merchant title / identifier flows have their own approval queues)

## Related

- [Dashboard](Dashboard)
- [Merchant Center](Platform-Merchant-Center) for feed/title actioning
