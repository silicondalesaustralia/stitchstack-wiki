---
title: Connections overview
nav_order: 30
parent: Connections
---

Route: `/settings/connections`

Central place to OAuth / API-connect platforms, link accounts to [dashboard views](Settings), re-auth, and request new connectors.

## Connection categories

| Category | Examples in product |
|----------|---------------------|
| Paid media | Google Ads, Meta Ads, Amazon Ads, TikTok, Pinterest, Reddit |
| Commerce | Shopify, WooCommerce, Amazon Seller Central |
| Analytics / search | GA4, Google Search Console, BigQuery, SERP API |
| Catalog | Google Merchant Center (via Merchant hub / OAuth) |
| Email / CRM | Klaviyo, HubSpot, Salesforce, Pipedrive, email connector |
| CMS / other | WordPress, Google NLP |
| Request | `/settings/connections/request` — ask for a missing connector |

## Views & scoping

Connected accounts are assigned to **dashboard views**. Home and hubs aggregate only accounts on the selected view (or all org accounts when view = all).

## Sync

Many platforms sync through `POST /api/sync/run` into Prisma (`dailyMetric`, `commerceOrder`, feed products, …). Some surfaces (notably Search Console historically) query live APIs. After connecting, run sync and confirm last-success times on the connection cards.

## Per-platform guides

- [Shopify](Connections-Shopify)
- [WooCommerce](Connections-WooCommerce)
- [Google Ads](Connections-Google-Ads)
- [Meta Ads](Connections-Meta-Ads)
- [GA4](Connections-GA4)
- [Other connections](Connections-Other)
