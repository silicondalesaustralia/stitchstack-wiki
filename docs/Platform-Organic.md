---
title: Organic hub
nav_order: 44
parent: Platform hubs
---

Routes:

- `/organic` — Organic overview (product nav label “Organic”)
- `/google-search-console` — dedicated GSC page (legacy / admin surfaces)

## Features

- Search Console clicks, impressions, CTR, average position
- Trends and comparison deltas
- Inputs for cannibalisation / SEO tooling documented under `docs/`
- Organic search / social channel credit on the home attribution pie when journeys resolve there

## Data note

GSC may be live API rather than fully Prisma-synced depending on org setup. BigQuery-backed organic ingest is documented in `docs/organic-bigquery-ingest.md` and related handoffs.

## Related

- [Connections — Other](Connections-Other)
- [AI referrals](Platform-AI-Referrals)
