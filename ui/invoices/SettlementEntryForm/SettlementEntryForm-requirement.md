---
title: "SettlementEntryForm-requirement"
status: draft
updated: "2026-12-08"
doc-id: "mb-14b35e43"
---
# SettlementEntryForm — Screen Requirement

## 1. Form

| Item | Value |
|---|---|
| Module path | `invoices.SettlementEntryForm` |
| Purpose | Record money received outside Stripe (bank transfer, cheque, cash), or complete a Stripe payment that is awaiting conversion, with the amount actually received in the system currency (F-15, F-16) |
| Screen type and width | Dialog content — opened over the invoice or payment list |
| Layout | `layouts.AdminLayout` |
| Route | None — opened from `invoices.InvoiceViewerForm` or `invoices.PaymentListForm` |

## 2. Elements

| Element | Theme component | Why this component | Role | `wrap_on` | Tooltip phrase key |
|---|---|---|---|---|---|
| Heading | `m3.Heading` (`hdg_settlement`) | "Record settlement" | `headline-small` | — | — |
| Method selector | `m3.DropdownMenu` (`dd_settle_method`, hidden for awaiting conversion) | Bank transfer, cheque, cash | `outlined-select` | — | `invoices.payment_method` |
| Settlement date | `m3.DatePicker` (`dp_settle_date`, outlined) | When the money arrived | `outlined-date` | — | `settlement.date` |
| Reference field | `m3.TextBox` (`txt_settle_reference`, outlined) | Bank or cheque reference | `outlined-input` | — | `settlement.reference` |
| Amount paid field | `m3.TextBox` (`txt_settle_amount`, type `number`, outlined) | In the invoice currency | `outlined-input` | — | `invoices.payment_amount` |
| Amount received field | `m3.TextBox` (`txt_settle_system_amount`, type `number`, outlined) | In the system currency, as on the bank statement | `outlined-input` | — | `settlement.system_amount` |
| Save button | `m3.Button` (`btn_settle_save`, filled) | Records the settlement | `primary-button` | — | `settlement.save` |
| Help icon | `components.HelpTooltipComponent` (help entry `invoices.settlement`) | The feature's tooltip and help video | — | — | `help.invoices.settlement.tooltip` |

## 3. Data

| Element | Table | Column |
|---|---|---|
| Settlement | `payments` | `method`, `settled_at`, `notes`, `amount`, `currency`, `system_amount`, `actual_rate`, `realised_fx_gain_loss`, `status`, `recorded_by` |

## 4. Actions

| Action | Event handler | Server function | Result |
|---|---|---|---|
| Save | `btn_settle_save_click` | `record_settlement` (`server_payments/payment_service`) | The payment succeeds; the invoice becomes partly paid or paid; the realised exchange gain or loss is calculated; the action is written to `financial_audit_log` |

## 5. Empty State

| Part | Content |
|---|---|
| Icon | None — opened for one record |
| Heading | None — not applicable |
| Body text | None — not applicable |
| Primary action | None — not applicable |

## 6. Access

| Role | Scope |
|---|---|
| Owner | all |
| Manager | all |
| Admin | none |
| Staff | none |
| Customer | none |
| SignedOut | none |

Per the access matrix.

## 7. Text

| Phrase key | English text |
|---|---|
| `settlement.date` | Date received |
| `settlement.reference` | Reference |
| `settlement.system_amount` | Amount received in {currency} |
| `settlement.save` | Save |

## 8. Help Videos

| Process | Help video |
|---|---|
| Recording a bank transfer or cheque | `master_template` help entry `invoices.settlement` — played in the app language |

## 9. User Flows

| Flow | Part this form plays |
|---|---|
| UF-14 Invoices, payment terms and refunds | Recording money received outside Stripe |
