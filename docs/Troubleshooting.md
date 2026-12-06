---
title: Troubleshooting
nav_order: 60
---

## Numbers don’t match Shopify / Woo

1. Confirm date range + timezone on the dashboard view
2. Confirm refunds-in-period treatment (Blended Net is after returns processed in range)
3. Check Totals mode — [As attributed vs Match source of truth](Source-of-Truth)
4. Inspect Unattributed / Unknown / Collective rows
5. Do **not** sum Meta + Google platform conversion values and expect Shopify total

## Meta section ≠ Meta row in channels table

Platform cards can show Meta click/view conversion value while the attribution pie uses StitchStack credit. Reports should keep display metrics consistent with the dash card where configured; Match totals still use StitchStack shares.

## Attribution coverage low

- Pixel installed on all templates? ([Tracking audit](Tracking-Audit))
- GA4 purchases firing with stable transaction IDs?
- Click IDs surviving to thank-you / purchase?
- Consent mode blocking identifiers?

## Sync stale

- Re-auth connection
- Run sync from Connections
- Check platform status = active and assigned to the current dashboard view

## Pushback not uploading

- Conversion action / dataset configured
- Upload permissions on the ad account
- Eligible identifiers within lookback
- Review attribution settings Google Ads / Meta tabs

## Blank or locked nav

- Product plan entitlements ([Products](Products-Entitlements))
- Mode filters (ecom vs service)
- Platform not connected → hub hidden on full connection-gated nav

## Related engineer docs

Many deep incident / handoff notes live in `/docs` (pixel stitching, pushback audits, GMC, organic, partner installs). Prefer those for implementation detail; prefer this wiki for operator-facing behaviour.
