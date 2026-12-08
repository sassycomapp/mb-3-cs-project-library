---
title: "22 — F-16 System and display currencies"
status: open
labels: [ready-for-agent]
created: 2026-11-17
doc-id: "mb-926ed6a9"
updated: "2026-12-08"
---

## Description

**Feature:** F-16 System and display currencies (architecture reference §12 F-16; the immutable system currency and exchange rate source ADRs; FR-16; SR-31). Rewritten 2026-12-08 per `docs-local/b16-financial-realignment.md`.
**Depends on:** 18 (the currency tab), 21 (services).

### Forms

- `settings.SettingsForm` Storefront Currency tab (Owner, Manager): system currency read-only; display mode (system currency, one nominated currency for all regions, or region-by-region currency); rounding and margin
- The public website's country selector, for region-by-region mode

### Server functions

- `fx_service` — scheduled ingestion of `hmrc_monthly`, `boc_daily`, `ecb_daily` (Poland: previous working day), cross-rates in decimal arithmetic
- Daily recalculation of display prices from the system price; `price_for(item, country)` returns the display currency and price

### Tables

- `exchange_rates`, `business_profile`, `config`; `currency` on `bookings`, `service_orders`, `quotes`, `invoice`, `payments`

### Acceptance tests

- `SR-31`, `LG-04`, `LG-08`, `LG-14`, `DM-07`

### Security criteria

- AC-S10 pattern — prices and currencies are set on the server; a currency or price sent by the browser is never used
- The plan summary is the one exception to the money rules, and it is not this feature's (ADR `plan-summary-display-text`; ticket 48)

## Comments
