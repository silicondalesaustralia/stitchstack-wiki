---
title: API / MCP / bots
nav_order: 52
parent: Output & org
---

## Bots / reporting API

Internal reporting API under `src/lib/bots-api/` (channels, credits, device, auth). Handoff notes: `docs/stitchstack-bots-reporting-api.md`.

## MCP

MCP server tooling under `src/lib/mcp/` for connecting StitchStack data to AI assistants (allowed tools, auth, date ranges, platform namespaces). Aligns with product messaging that teams can use assistants they already run.

## Data Manager / pushback ingest

Attribution pushback stack includes Data Manager setup/ingest helpers for Google enhanced conversions style pipelines (`src/lib/attribution-pushback/`).

## Share / report snapshots

Public report tokens resolve via `/r/[token]` without requiring dashboard login.

## Related

- [Reports](Reports)
- [Conversion pushback](Conversion-Pushback)
