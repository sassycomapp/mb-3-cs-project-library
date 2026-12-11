---
title: "CurrencyTab-requirement"
status: draft
doc-id: "mb-ac4d6cd0"
updated: "2026-12-11"
---
# CurrencyTab — Screen Requirement

## 1. Form

| Item | Value |
|---|---|
| Module path | `settings.SettingsForm.CurrencyTab` |
| Purpose | Storefront Currency: shows the fixed system currency and sets the currency customers see and pay in (tickets 18 and 22, G-34) |
| Screen type and width | Settings panel inside `settings.SettingsForm` (1000 px) |
| Layout | Hosted by `settings.SettingsForm` |
| Route | None — a local tab of the hub |

## 2. Elements

| Element | Theme component | Why this component | Role | `wrap_on` | Tooltip phrase key |
|---|---|---|---|---|---|
| Tab panel container | Anvil `ColumnPanel` (`col_currency_tab`) | The tab's one column | — | mobile | — |
| System currency heading | `m3.Heading` (`hdg_system_currency`) | "System currency" | `headline-small` | — | `currency.system.title` |
| System currency value | `m3.Text` (`text_system_currency`) | Read-only: set by the tax country at onboarding | `body-medium` | — | `currency.system.fixed` |
| Storefront heading | `m3.Heading` (`hdg_storefront_currency`) | "Storefront currency" | `headline-small` | — | `currency.store.title` |
| Display mode selector | `m3.DropdownMenu` (`dd_currency_mode`) | System currency, one currency for all regions, or region by region | `outlined-select` | — | `currency.store.mode` |
| Nominated currency selector | `m3.DropdownMenu` (`dd_storefront_currency`, hidden unless one currency) | The one currency for all regions | `outlined-select` | — | `currency.store.currency` |
| Rounding selector | `m3.DropdownMenu` (`dd_rounding`) | Rounding of converted prices | `outlined-select` | — | `currency.store.rounding` |
| Margin field | `m3.TextBox` (`txt_margin`, outlined) | Percentage added on conversion; default 0 | `outlined-input` | — | `currency.store.margin` |
| Save button | `m3.Button` (`btn_save_currency`, filled) | Saves the storefront settings | `primary-button` | — | `currency.store.save` |
| Help icon | `components.HelpTooltipComponent` (help entry `settings.currency`) | The tab's tooltip and help video | — | — | `help.settings.currency.tooltip` |

## 3. Data

| Element | Table | Column |
|---|---|---|
| System currency | `business_profile` | `system_currency`, `tax_country` |
| Storefront | `business_profile` | `storefront_currency_mode`, `storefront_currency`, `storefront_rounding`, `storefront_margin_percent` |

## 4. Actions

| Action | Event handler | Server function | Result |
|---|---|---|---|
| Load the tab | `form_show` → `load_currency` | `settings_service` currency functions (`server_settings/settings_service`) | The current values arrive |
| Change the mode | `dd_currency_mode_change` | None | The nominated currency selector shows or hides |
| Save | `btn_save_currency_click` | `settings_service` currency functions | The settings are stored; display prices are recalculated daily at the official rate |

## 5. Empty State

| Part | Content |
|---|---|
| Icon | None — the tab always shows its settings |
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

## 7. Text

| Phrase key | English text |
|---|---|
| `currency.system.title` | System currency |
| `currency.system.fixed` | Your system currency is {currency}, set by your tax country. It cannot be changed. |
| `currency.store.title` | Storefront currency |
| `currency.store.mode` | Customers see prices in |
| `currency.store.currency` | Currency |
| `currency.store.rounding` | Rounding |
| `currency.store.margin` | Conversion margin (%) |
| `currency.store.save` | Save |

## 8. Help Videos

| Process | Help video |
|---|---|
| Choosing your storefront currency | `master_template` help entry `settings.currency` — played in the app language |

## 9. User Flows

| Flow | Part this form plays |
|---|---|
| UF-02 Owner onboarding | Shows the system currency set by the tax country |
| UF-44 Trying the demo apps | The demo's storefront settings can be tried |
