---
title: Tracking pixel
nav_order: 13
parent: Setup
---

Settings route: `/settings/attribution` (tab: Tracking pixel)

Also labelled **StitchStack Tracking Pixel** in the sidebar.

## Purpose

First-party collection of:

- Page / session touchpoints (with UTM, referrer, click IDs when present)
- Conversion / lead events (`convert`)

These feed the [attribution engine](Attribution) and support [conversion pushback](Conversion-Pushback).

## Install surfaces

Depending on stack:

- Generic snippet (site-wide)
- Shopify web pixel / theme app embedding
- WooCommerce / WordPress helpers
- Next.js / custom storefronts (partner docs under `docs/`)

Always verify with [Tracking audit](Tracking-Audit) after install.

## Settings tabs

| Tab | Contents |
|-----|----------|
| Tracking pixel | Snippet, install status, identity / capture health |
| Google Ads | Pushback / conversion action wiring |
| Meta | CAPI / dataset wiring |

## Related APIs

- Collect: `/api/attribution/collect`
- Convert: `/api/attribution/convert`
- Script: `/api/attribution/script`

## Related

- [Conversion pushback](Conversion-Pushback)
- [Onboarding](Onboarding)
