---
title: "PaymentGatewayForm-requirement"
status: draft
doc-id: "mb-16ac32db"
updated: "2026-12-08"
---
# PaymentGatewayForm — Screen Requirement

## 1. Form

| Item | Value |
|---|---|
| Module path | `settings.PaymentGatewayForm` |
| Purpose | The Payment Gateways tab: connect Stripe, the only online gateway; test/live mode; Stripe Tax status; publishable key on the form, secret keys only in the Vault (ticket 23, F-15) |
| Screen type and width | Editor, viewer, form — 900 px, sectioned panels |
| Layout | `layouts.AdminLayout` (opened from the Payment Gateways tab of Settings) |
| Route | None — opened from `settings.SettingsForm` |

## 2. Elements

| Element | Theme component | Why this component | Role | `wrap_on` | Tooltip phrase key |
|---|---|---|---|---|---|
| Stripe connection card | `m3.Card` (`card_stripe`, outlined) | Publishable key, connection status and test/live mode (DESIGN.md PaymentGatewayForm) | `surface-card` | mobile | — |
| Stripe publishable key field | `m3.TextBox` (`txt_stripe_publishable`, outlined) | Safe to expose in client-side code (DESIGN.md PaymentGatewayForm) | `outlined-input` | — | `gateways.stripe.publishable` |
| Stripe status | `m3.Chip` (`chip_stripe_status`, type `input`, removable=False) | Connected / Not connected, as an outlined pill with the word | — | — | `gateways.stripe.connected` |
| Stripe test mode switch | `m3.Switch` (`sw_test_mode`) | Sandbox and live keys (DESIGN.md PaymentGatewayForm) | — | — | `gateways.test_mode` |
| Stripe Tax status | `m3.Chip` (`chip_stripe_tax_status`, type `input`, removable=False) | Stripe Tax active, and Tax Complete if the client chose it | — | — | `gateways.stripe_tax` |
| Vault notice | `m3.Card` (`card_vault_notice`, outlined) | A Vault notice explains where secret keys are stored (DESIGN.md PaymentGatewayForm): "No secret key input on this form" | `surface-card` | mobile | — |
| Vault notice text | `m3.Text` (`text_vault_notice`) | The notice | `body-small` | — | `gateways.vault_notice` |
| Open the Vault link | `m3.Link` (`lnk_open_vault`) | Opens `settings.VaultForm` (Owner only) | `tertiary-button` | — | `gateways.open_vault` |
| Save button | `m3.Button` (`btn_save_gateways`, filled) | Saves the publishable configuration | `primary-button` | — | `gateways.save` |
| Saved confirmation | `m3.Snackbar` (Python class, in code) | Confirms the save | — | — | `gateways.saved` |
| Help icon | `components.HelpTooltipComponent` (help entry `settings.gateways`) | The feature's tooltip and help video | — | — | `help.settings.gateways.tooltip` |

## 3. Data

| Element | Table | Column |
|---|---|---|
| Stripe | `payment_config` | `stripe_publishable_key`, `stripe_connected`, `stripe_connected_at`, `test_mode`, `configured_at` |
| Stripe Tax | `business_profile` | `stripe_tax_complete_active` |
| Secret keys | `vault` | `stripe_secret_key`, `stripe_webhook_secret` — entered only in the Vault (adr-payment-security-boundary-vault) |

## 4. Actions

| Action | Event handler | Server function | Result |
|---|---|---|---|
| Load the form | `form_show` → `load_gateways` | `settings_service` read (`server_settings/settings_service`) | The publishable values and statuses arrive; secret fields never appear (the hard-fail guard before any broader handler, adr-payment-security-boundary-vault) |
| Save | `btn_save_gateways_click` | `settings_service` save (the payment-config save path) | The publishable keys and modes are saved; gateway changes are audited (AC-S12) |
| Open the Vault | `lnk_open_vault_click` | None | `settings.VaultForm` opens (Owner only; TOTP on every open) |

## 5. Empty State

| Part | Content |
|---|---|
| Icon | None — the form always shows its cards |
| Heading | None — not applicable |
| Body text | None — not applicable |
| Primary action | None — not applicable |

## 6. Access

| Role | Scope |
|---|---|
| Owner | all |
| Manager | none |
| Admin | none |
| Staff | none |
| Customer | none |
| SignedOut | none |

Per `access-matrix.yaml` `settings_tabs.PaymentGateways`; gateway configuration is Owner only and RBAC-governed.

## 7. Text

| Phrase key | English text |
|---|---|
| `gateways.stripe.publishable` | Stripe publishable key |
| `gateways.stripe.connected` | Connected |
| `gateways.stripe.not_connected` | Not connected |
| `gateways.test_mode` | Test mode |
| `gateways.stripe_tax` | Stripe Tax |
| `gateways.vault_notice` | Your secret keys are stored only in the Vault, encrypted, and are never shown on this form. |
| `gateways.open_vault` | Open the Vault |
| `gateways.save` | Save |
| `gateways.saved` | Payment settings saved. |

## 8. Help Videos

| Process | Help video |
|---|---|
| Connecting Stripe | `master_template` help entry `settings.gateways` — played in the app language |
| Where the secret keys live | `master_template` help entry `gateways.vault` |

## 9. User Flows

| Flow | Part this form plays |
|---|---|
| UF-02 Owner onboarding | The wizard's step 7 links here to connect Stripe |
| UF-05–UF-10 Bookings, orders and packages | The gateways these flows pay through |
| UF-04 Opening the Vault | The secret keys' home |
| UF-44 Trying the demo apps | In demo mode payments run on the gateways' test keys |
