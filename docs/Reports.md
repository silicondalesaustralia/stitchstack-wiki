---
title: Reports
nav_order: 50
parent: Output & org
---

Routes:

- In-app report builder / templates (dashboard export flows)
- Shared links: `https://stitchstack.app/r/<token>` (`src/app/r`, `(report)` group)

## What a report can include

Driven by the dashboard layout + report section catalog:

- Metric sections (Blended, paid platforms, email, …) with selected widgets
- Charts: net revenue vs ad spend; revenue attribution
- Channels table (with footer totals aligned to Totals mode / source of truth)
- Collective suppliers table (when present)
- Pending fulfillment (when present)
- Attribution model + basis metadata so readers know how credit was calculated

## Templates & branding

- Saved templates / URL config (`report-templates`, `report-template-url`)
- Org branding on shared snapshots (`report-branding`)
- CSV export helpers

## Reading channel totals

When **Match source of truth** is on, channel table footer totals should reconcile to Blended Net revenue (or lead total). Platform-reported Meta/Google columns are reference — do not sum them into that footer.

If a Meta section card shows click conversion value, the Meta **row** in the channels table should follow the same display metric while Match totals still use StitchStack credit shares.

## Related

- [Dashboard](Dashboard)
- [Source of truth](Source-of-Truth)
- [Attribution models](Attribution-Models)
