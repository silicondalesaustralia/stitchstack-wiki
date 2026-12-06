---
title: Modes
nav_order: 11
parent: Setup
---

Org setting: `modeActive` with optional `modesEnabled` for dual-mode orgs.

| Mode | ID | Primary outcomes | Typical cards |
|------|-----|------------------|---------------|
| **Ecommerce** | `ecom` | Orders, net revenue, ROAS, AOV | Blended revenue, spend, ROAS, commerce sections |
| **Lead / Service** | `service` | Leads, CPL, lead value | Lead counts, attributed leads, CRM hub |

## What changes

- Default dashboard widget visibility (`requiresMode` on the widget catalog)
- Labels (e.g. CPA → CPL in service mode)
- Report charts (service mode drops net revenue vs spend chart)
- Sidebar items (Shopify / WooCommerce for ecom; Leads for service)

## Dual mode

Orgs with both modes enabled can switch the active mode. Attribution and connections stay; the KPI surface switches.

## Related

- [Dashboard](Dashboard)
- [Leads](Leads)
- [Attribution](Attribution)
