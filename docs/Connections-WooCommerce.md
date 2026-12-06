---
title: WooCommerce
nav_order: 32
parent: Connections
---

Settings: `/settings/connections/woocommerce`  
Hub: `/woocommerce`

## What it provides

- Orders / refunds / SKU rollups via Woo REST API
- Order attribution meta (`_wc_order_attribution_*`) when Woo tracking is enabled
- Catalog for GMC feed primary or supplemental enrichment
- Transaction ID alignment with GA4 for reconciliation

## Setup notes

1. Generate Woo REST API keys with read access to orders / products
2. Enter store URL + keys in Connections
3. Sync and verify net revenue vs Woo reports
4. Install site pixel; keep GA4 purchase transaction IDs aligned with order numbers where possible

See also internal connector notes: `docs/woocommerce-rest-api-connector.md`.

## Related

- [Commerce](Platform-Commerce)
- [Platform GA4](Platform-GA4)
