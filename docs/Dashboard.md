---
title: Dashboard
nav_order: 20
parent: Core
---

Route: `/`

The home dashboard is the primary StitchStack surface: blended store (or lead) performance, customisable metric sections, attribution breakdown, and export into [Reports](Reports).

## Layout model

- **Sections** — Blended, Expenses / P&L, paid platforms, organic, email, AI referral, commerce, leads, etc.
- **Widgets (cards)** — each has an id like `meta_ads.spend` or `google_ads.attributed_roas`
- **Source badge** — `platform` (ad API) vs `stitchstack` (touchpoint engine)
- Layout is stored per dashboard view (`dashboardLayout` config)

Users can add/remove sections and metrics. Paid sections commonly show **twin** cards: platform conversion value / ROAS next to StitchStack attributed revenue / ROAS.

## Filters

Shared across home and many hubs:

- Date range (timezone-aware to the view / org)
- Compare previous period
- Dashboard view (scoped connected accounts)
- Attribution model
- Totals mode: As attributed vs Match source of truth — see [Source of truth](Source-of-Truth)
- Attribution basis (revenue vs leads where applicable)

## Blended section

Cross-channel business KPIs, not a restatement of Meta/Google conversion value:

- Net revenue (commerce-first waterfall; refunds processed in range)
- Ad spend (sum of connected ad `dailyMetric.spend`)
- Blended ROAS, TACoS, orders / AOV, margin inputs when overheads / COGS exist

See also [Overheads](Overheads).

## Attribution block

Channel pie / table using the selected touchpoint model. Platform-reported Meta/Google conversion value may appear as reference columns — **not** added into the attributed total. Details: [Attribution](Attribution).

## Data flow (high level)

1. Resolve filters + scoped accounts for the dashboard view
2. Load synced Prisma data (`dailyMetric`, `commerceOrder`, GA4 events, first-party touchpoints, …)
3. Aggregate homepage overview + layout widgets
4. Run attribution engine for channel slices
5. Render cards, charts, channel table

## Related hubs

Drilldowns from cards go to platform pages such as `/google-ads`, `/meta-ads`, `/ga4`, `/shopify`, `/merchant-center`.
