---
title: Shopify
nav_order: 31
parent: Connections
---

Settings: `/settings/connections/shopify`  
Hub: `/shopify`

## What it provides

- Orders, refunds, line items → commerce metrics and Blended Net revenue
- Product catalog for Merchant Center feed setup / enrichment
- Customer journey / attribution metadata when present on orders
- Shopify Collective supplier detection (Channel + tags)
- Optional web pixel for first-party stitching

## Setup notes

1. Install / authorize the StitchStack Shopify app (see `shopify.app.toml` for app config in repo)
2. Select store, link to dashboard view
3. Sync orders
4. Install tracking pixel / web pixel ([Tracking pixel](Tracking-Pixel))
5. Confirm order counts vs Shopify Admin for a short date range

## Related hubs

- [Commerce](Platform-Commerce)
- [Merchant Center](Platform-Merchant-Center)
- [Attribution](Attribution)
