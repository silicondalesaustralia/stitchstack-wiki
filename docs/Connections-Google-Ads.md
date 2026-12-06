---
title: Google Ads connect
nav_order: 33
parent: Connections
---

OAuth connect from Connections; hub at `/google-ads`.

## What it provides

- Campaign / day metrics into `dailyMetric` (spend, clicks, impressions, conversions, conversion value)
- Platform cards on the dashboard (spend, platform ROAS, CTR, CPA, …)
- StitchStack twin cards (attributed revenue, attributed ROAS, …)
- Conversion action discovery for [pushback](Conversion-Pushback)
- Shopping / product query support with Merchant Center

## Setup notes

1. OAuth with access to the correct MCC / customer
2. Link account(s) to the dashboard view
3. Sync
4. Configure conversion upload action under Tracking → Google Ads tab
5. Prefer aligning offline conversion windows with your sales cycle

## Related

- [Platform — Google Ads](Platform-Google-Ads)
- [Conversion pushback](Conversion-Pushback)
