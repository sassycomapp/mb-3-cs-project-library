---
title: "b16-financial-realignment"
updated: "2026-12-10"
doc-id: "mb-4b717e66"
---
# Gate 16 Delta Addendum: Financial Realignment (mb-3-cs, App 1)

## 1. Disclosure

Gate 16 (`concept-locked`) was passed on financial rules that are superseded. The gate is not re-run. This addendum records every change to what the gate locked. Existing PDLF outputs, receipts, ledger rows and screen requirement files are unchanged and stand as the record of work done.

Where this addendum and an earlier mb-3-cs document differ on a financial matter, this addendum and the Financial ADRs in `project-library-global/adr-global` apply.

Superseded rules the gate was passed on: a second online gateway; local currencies switched on market by market with client-set rates and local prices; a client tax-rate setting; invoice issue on booking completion; invoice PDFs held as app media.

## 2. Superseded requirements

| Requirement | Replaced by |
|---|---|
| FR-15 Invoicing and payments | Stripe only, with Stripe Tax (Tax Complete optional); one tax point; issued invoices never change; Credit Notes `CN-{YYYY}-{SEQ}`; EN 16931 XML; Xero, QuickBooks, Wave and CSV exports |
| FR-16 System and local currencies | System currency derived from tax country and fixed; storefront display in system currency, one nominated currency, or the currency of the customer's region; daily conversion at the official rate with optional rounding and margin |
| SR-17a Second-gateway orders | Withdrawn. The rule that the server sets every amount stays |
| SR-20 Invoice on completion | An advance payment issues a Paid Invoice at once; completion issues a Balance Invoice only when a balance is due. The review task and request are unchanged |
| SR-27 Tax from a stored rate | Stripe Tax calculates tax; amounts are stored per invoice line; the app holds no tax rates |
| SR-30 Webhooks | Kept, and limited to the eight Stripe events of the monetary precision and webhook ADR |
| SR-31 Currency behaviour | System currency stays fixed; the per-market local currency rule is replaced by the three display modes |

## 3. Glossary

- Removed: the other online gateways, `local_currencies`, `service_local_prices`.
- Added: `credit_notes`, `credit_note_items`, `exchange_rates`, `financial_audit_log`, `service_orders`, Stripe Tax.

## 4. Schema delta (Step 17)

- Remove: `local_currencies`, `service_local_prices`.
- Add: `exchange_rates`, `credit_notes`, `credit_note_items`, `financial_audit_log`.
- Change `business_profile`: fixed `tax_country`, `rate_source`, `rate_timing`; `stripe_tax_complete_active`; storefront currency mode, rounding and margin.
- Change `invoice`: `pdf_url` replaced by `pdf_r2_key` and `einvoice_xml_r2_key`; add `exchange_rate`, `exchange_rate_source`, `tax_amount_system`, `tax_calculation_id`, `tax_transaction_id`, `customer_tax_id`, `reverse_charge`, `supply_date`.
- Change `invoice_items`: add `line_type`, `tax_code`, `discount_amount`.
- Change `payments`: add `kind`, `actual_rate`, `realised_fx_gain_loss`, `original_payment_id`, `balance_transaction_id`, `payout_id`, status `awaiting_conversion`; remove the second gateway's fields.
- Change `services`: add `free_cancel_hours`, `refund_percentage`, `no_show_forfeit_deposit`.
- Trade tables link upward (`invoice_ids`, `payment_ids`, `credit_note_ids`); no financial table links to a trade table.

Column detail: master implementation plan, section 5.

## 5. Test delta (Step 18)

- Retire: second-gateway sandbox tests (4.20, 4.21) and tests that issue invoices only on booking completion.
- Add: LG-08 to LG-14 and ST-15 of the global test catalogue.

## 6. Affected tickets and screens

| Item | Change |
|---|---|
| Shared components | Remove the second gateway's button component; add currency selector and tax-inclusive label |
| F-03 Onboarding | Locks on tax country, system currency, rate source and timing; Stripe account and Stripe Tax checks; EU notice |
| F-05 Settings | Storefront Currency tab replaces local currencies; Stripe credentials rotated by the Owner with a second factor |
| F-10, F-11 Services and bookings | Cancellation policy fields; Paid Invoice on advance payment; Credit Note on refund |
| F-15 Invoicing and payments | Rebuilt on the Financial ADRs |
| F-16 Currencies | Official rate ingestion and daily price recalculation replace manual price tables |
| F-28, F-29 Accounts and data | Exchange gain and loss line; four exports; R2 paths for XML and Credit Note PDFs |
| New screens | Credit Note list and viewer; Storefront Currency settings; offline and awaiting-conversion payment entry |
| Step 19 flows, `access-matrix.yaml`, `ui/` | Updated for the items above |

## 7. Files that still link to removed ADRs

- `docs-local/DESIGN.md`
- `docs-local/design/app1/design-doc-first-concept.md`, `design-doc.md`, `threat-model.md`
- `pdlf-outputs/b12/` design documents (two)
- `pdlf-outputs/b14/mb-3-cs-b14-app1-reviewed-plan.md`
- `pdlf-outputs/b15/` receipt, reviewed plan and threat model
- `pdlf-outputs/b16/mb-3-cs-b16-app1-receipt.md`
- `pdlf-outputs/c20/mb-3-cs-c20-app1-design.md`
- `pdlf-outputs/c22/mb-3-cs-c22-app1-receipt.md`
- `ui/settings/PaymentGatewayForm/PaymentGatewayForm-requirement.md`
- `ui/settings/SettingsForm/CurrencyTab/CurrencyTab-requirement.md`

## 8. Requirements documents still to be updated

`docs-standard-local/product-requirements-document.md` and `software-requirements-specification.md` still state the superseded requirements.
