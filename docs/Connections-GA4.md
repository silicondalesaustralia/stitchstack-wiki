---
title: GA4 connect
nav_order: 35
parent: Connections
---

Settings: `/settings/connections/ga4`  
Hub: `/ga4`

## What it provides

- Purchase / conversion events with transaction IDs, revenue, source/medium/campaign
- Channel-group storytelling and reconciliation vs commerce
- Session signals that improve journey stitching with the pixel
- AI referral classification inputs
- Optional BigQuery export paths (see `docs/ga4-bigquery-export.md`)

## Setup notes

1. OAuth Google account with GA4 property access
2. Select property / data streams as prompted
3. Sync purchase events
4. On GA4 hub, review matched vs commerce-only / GA4-only gaps

## Related

- [Platform — GA4](Platform-GA4)
- [AI referrals](Platform-AI-Referrals)
- [Attribution](Attribution)
