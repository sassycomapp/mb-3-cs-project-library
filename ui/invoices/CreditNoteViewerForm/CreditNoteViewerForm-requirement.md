---
title: "CreditNoteViewerForm-requirement"
status: draft
updated: "2026-12-08"
doc-id: "mb-ae8b6c39"
---
# CreditNoteViewerForm — Screen Requirement

## 1. Form

| Item | Value |
|---|---|
| Module path | `invoices.CreditNoteViewerForm` |
| Purpose | One credit note, read-only, with its PDF; a credit note is never changed or deleted (F-15) |
| Screen type and width | Editor, viewer, form — 900 px, sectioned panels |
| Layout | `layouts.AdminLayout` |
| Route | None — opened from `invoices.CreditNoteListForm` or `invoices.InvoiceViewerForm` |

## 2. Elements

| Element | Theme component | Why this component | Role | `wrap_on` | Tooltip phrase key |
|---|---|---|---|---|---|
| Page title | `m3.Heading` (`hdg_credit_note`) | The credit note number, `headline-large` | `page-title` | — | — |
| Details panel | `m3.Card` (`card_cn_details`, outlined) | Customer, issue date, reason | `surface-card` | mobile | — |
| Original invoice link | `m3.Link` (`lnk_original_invoice`) | Opens the corrected invoice | `tertiary-button` | — | `creditnotes.original` |
| Lines grid | Anvil `DataGrid` (`dg_cn_items`) | Description, quantity, unit amount, tax, total | — | mobile | — |
| Totals panel | `m3.Card` (`card_cn_totals`, outlined) | Subtotal, tax, total | `surface-card` | mobile | — |
| Download PDF button | `m3.Button` (`btn_cn_download`, filled) | The private PDF through a short-lived link | `primary-button` | — | `invoices.download` |
| Help icon | `components.HelpTooltipComponent` (help entry `invoices.credit_note`) | The feature's tooltip and help video | — | — | `help.invoices.credit_note.tooltip` |

## 3. Data

| Element | Table | Column |
|---|---|---|
| Details | `credit_notes` | `credit_note_number`, `original_invoice_id`, `issued_at`, `reason`, `currency`, `subtotal_amount`, `tax_amount`, `total_amount`, `pdf_r2_key` |
| Lines | `credit_note_items` | `description`, `quantity`, `unit_amount`, `tax_amount`, `line_total` |

## 4. Actions

| Action | Event handler | Server function | Result |
|---|---|---|---|
| Load | `form_show` → `load_credit_note` | `get_credit_note` (`server_payments/credit_note_service`) | The panels fill |
| Open the invoice | `lnk_original_invoice_click` | None | `invoices.InvoiceViewerForm` opens |
| Download | `btn_cn_download_click` | `get_credit_note` | The PDF opens |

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
| `creditnotes.original` | Original invoice |

## 8. Help Videos

| Process | Help video |
|---|---|
| Reading a credit note | `master_template` help entry `invoices.credit_note` — played in the app language |

## 9. User Flows

| Flow | Part this form plays |
|---|---|
| UF-14 Invoices, payment terms and refunds | The correction's record and PDF |
