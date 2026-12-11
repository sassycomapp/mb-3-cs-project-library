---
title: "CreditNoteListForm-requirement"
status: draft
updated: "2026-12-11"
doc-id: "mb-3a27a920"
---
# CreditNoteListForm — Screen Requirement

## 1. Form

| Item | Value |
|---|---|
| Module path | `invoices.CreditNoteListForm` |
| Purpose | Every credit note, newest first, with search (G-32) |
| Screen type and width | List — 1200 px, full width: header, filters, data grid |
| Layout | `layouts.AdminLayout` |
| Route | None — opened from the admin navigation |

## 2. Elements

| Element | Theme component | Why this component | Role | `wrap_on` | Tooltip phrase key |
|---|---|---|---|---|---|
| Page title | `m3.Heading` (`hdg_credit_notes`) | "Credit Notes", `headline-large` | `page-title` | — | `creditnotes.title` |
| Search field | `m3.SearchBar` (`srch_credit_notes`) | Search by number or customer | — | — | `creditnotes.search` |
| Credit note grid | Anvil `DataGrid` (`dg_credit_notes`) | Number, invoice, customer, date, total | — | mobile | — |
| Credit note row | Anvil `DataRowPanel` (`drp_credit_note_*`) | One credit note per row | — | — | — |
| View button | `m3.IconButton` (`ibtn_view_*`) | Opens the credit note | `icon-button` | — | `creditnotes.view` |
| Help icon | `components.HelpTooltipComponent` (help entry `invoices.credit_notes`) | The feature's tooltip and help video | — | — | `help.invoices.credit_notes.tooltip` |

## 3. Data

| Element | Table | Column |
|---|---|---|
| Grid | `credit_notes` | `credit_note_number`, `original_invoice_id`, `issued_at`, `total_amount`, `currency` |

## 4. Actions

| Action | Event handler | Server function | Result |
|---|---|---|---|
| Load the list | `form_show` → `load_credit_notes` | `list_credit_notes` (`server_payments/credit_note_service`) | The grid arrives |
| Search | `srch_credit_notes_search` | the same read | The grid reloads |
| View | `ibtn_view_*_click` | None | `invoices.CreditNoteViewerForm` opens |

## 5. Empty State

| Part | Content |
|---|---|
| Icon | Document icon (`mi:description`) |
| Heading | `creditnotes.empty.title` |
| Body text | `creditnotes.empty.body` |
| Primary action | None — credit notes are issued from an invoice |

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
| `creditnotes.title` | Credit Notes |
| `creditnotes.search` | Search by number or customer |
| `creditnotes.view` | View |
| `creditnotes.empty.title` | No credit notes yet |
| `creditnotes.empty.body` | Credit notes appear here when you refund or correct an invoice. |

## 8. Help Videos

| Process | Help video |
|---|---|
| Finding your credit notes | `master_template` help entry `invoices.credit_notes` — played in the app language |

## 9. User Flows

| Flow | Part this form plays |
|---|---|
| UF-14 Invoices, payment terms and refunds | The record of every correction |
