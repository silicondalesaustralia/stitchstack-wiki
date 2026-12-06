---
title: Attribution models
nav_order: 22
parent: Core
---

All channels on a given view use the **same** selected model. Switch the model in dashboard filters / view settings; reports record which model was selected.

| Model ID | Credit rule |
|----------|-------------|
| `first_click` | 100% to the first touchpoint |
| `last_click` | 100% to the last non-direct (or last) touch before conversion |
| `linear` | Equal weight across touchpoints |
| `time_decay` | Newer touches get more credit (half-life configurable) |
| `position_based` | Higher weight on first and last; remainder split across middle (edge weight configurable) |

## How to choose

| Goal | Prefer |
|------|--------|
| Upper-funnel / brand discovery | First click or position-based |
| Optimising bottom-funnel bids | Last click |
| Balanced multi-touch story | Linear or position-based |
| Recency matters (short sales cycle) | Time decay |

## Important behaviours

- **Fractional conversions** — multi-touch models split order/lead counts across channels
- **Same model everywhere** on that view — paid, organic, email, AI rows are comparable
- Hub pages that count only confirmed platform orders may disagree with fractional credit totals

## Related

- [Attribution](Attribution)
- [Source of truth](Source-of-Truth)
