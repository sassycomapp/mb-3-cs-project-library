---
title: "PaymentGatewayForm-requirement"
status: draft
doc-id: "mb-16ac32db"
updated: "2026-12-10"
---
# PaymentGatewayForm — Screen Requirement

## 1. Form

| Item | Value |
|---|---|
| Module path | `settings.PaymentGatewayForm` |
| Purpose | The Payment Gateway tab: the client's own Stripe account, its status as Stripe reports it, test/live mode, card readers, Stripe Tax status and registrations, and selling-destination notices. Controls, sources and rules follow `stripe-config.md` section 9 (F-15, F-S07) |
| Screen type and width | Editor, viewer, form — 900 px, sectioned panels |
| Layout | `layouts.AdminLayout` (opened from the Payment Gateway tab of Settings) |
| Route | None — opened from `settings.SettingsForm` |

## 2. Elements

### 2.1 Stripe account

| Element | Theme component | Why this component | Role | `wrap_on` | Tooltip phrase key |
|---|---|---|---|---|---|
| Stripe account card | `m3.Card` (`card_stripe_account`, outlined) | Groups the account section | `surface-card` | mobile | — |
| Connection status | `m3.Chip` (`chip_connection_status`, type `input`, removable=False) | Ready / Action needed / Not connected, from `card_payment_available` and `stripe_account_id` | — | — | `gateways.connection_status` |
| Status notice | `m3.Text` (`text_status_notice`) | The notice of the first failed condition (N-02 to N-09), or N-01 when no key is entered | `body-medium` | — | — |
| Account details | `RepeatingPanel` (`rp_account_details`) | Label and value rows: account ID, country, default currency, payments enabled, payouts enabled | — | mobile | — |
| Outstanding requirements | `RepeatingPanel` (`rp_requirements`) | One row per Stripe requirement code; hidden when none | — | mobile | — |
| Publishable key field | `m3.TextBox` (`txt_stripe_publishable`, outlined) | The publishable key of the current mode | `outlined-input` | — | `gateways.stripe.publishable` |
| Save publishable key | `m3.Button` (`btn_save_publishable`, outlined) | Saves the publishable key | `secondary-button` | — | `gateways.save_publishable` |
| Enter or replace key | `m3.Button` (`btn_enter_key`, filled) | Opens the Vault at the Stripe key entry; the restricted key is entered only there | `primary-button` | — | `gateways.enter_key` |
| Re-check now | `m3.Button` (`btn_recheck`, outlined) | Refreshes the status from Stripe; visible once a key is entered | `secondary-button` | — | `gateways.recheck` |
| Create a Stripe account | `m3.Link` (`lnk_stripe_register`) | Opens `https://dashboard.stripe.com/register` in a new tab; visible while no key is entered | `tertiary-button` | — | `gateways.stripe_register` |
| Open Stripe Dashboard | `m3.Link` (`lnk_stripe_dashboard`) | Opens `https://dashboard.stripe.com` in a new tab | `tertiary-button` | — | `gateways.stripe_dashboard` |
| Disconnect | `m3.Button` (`btn_disconnect`, text) | Disconnects Stripe after confirmation and a fresh authenticator code; visible once a key is entered | `tertiary-button` | — | `gateways.disconnect` |

### 2.2 Payments

| Element | Theme component | Why this component | Role | `wrap_on` | Tooltip phrase key |
|---|---|---|---|---|---|
| Payments card | `m3.Card` (`card_payments`, outlined) | Groups the payments section | `surface-card` | mobile | — |
| Mode switch | `m3.Switch` (`sw_live_mode`) | Off = Test, On = Live; Live allowed only when live conditions pass; N-15 and a fresh authenticator code before switching | — | — | `gateways.live_mode` |
| Card payment status | `m3.Chip` (`chip_card_payment`, type `input`, removable=False) | Available / Unavailable | — | — | `gateways.card_payment` |
| Card readers | `RepeatingPanel` (`rp_card_readers`) | One row per reader: label, location, online state, Remove button | — | mobile | — |
| Add card reader | `m3.Button` (`btn_add_reader`, outlined) | Registration code and address; disabled with N-14 where readers are not supported | `secondary-button` | — | `gateways.add_reader` |
| Reader registration code field | `m3.TextBox` (`txt_reader_code`, outlined) | Shown when adding a reader | `outlined-input` | — | `gateways.reader_code` |
| Reader address | `m3.DropdownMenu` (`dd_reader_address`) | The client's business address or a stock location | — | — | `gateways.reader_address` |
| Remove card reader | `m3.Button` (`btn_remove_reader`, text, in each reader row) | Removes the reader after confirmation | `tertiary-button` | — | `gateways.remove_reader` |

### 2.3 Tax

| Element | Theme component | Why this component | Role | `wrap_on` | Tooltip phrase key |
|---|---|---|---|---|---|
| Tax card | `m3.Card` (`card_tax`, outlined) | Groups the tax section | `surface-card` | mobile | — |
| Stripe Tax status | `m3.Chip` (`chip_stripe_tax_status`, type `input`, removable=False) | Stripe Tax status as Stripe reports it: Active or Pending | — | — | `gateways.stripe_tax` |
| Head office address | `m3.Text` (`text_head_office`) | As Stripe Tax holds it | `body-medium` | — | — |
| Registrations | `RepeatingPanel` (`rp_registrations`) | Country, state, status, start and end dates | — | mobile | — |
| Home registration answer | `m3.Text` (`text_home_registered`) | The onboarding answer (`home_tax_registered`) | `body-medium` | — | `gateways.home_registered` |
| Coverage warnings | `RepeatingPanel` (`rp_coverage_warnings`) | One N-12 row per item type and country group affected; hidden when none | — | mobile | — |
| Manage tax in Stripe | `m3.Link` (`lnk_stripe_tax`) | Opens `https://dashboard.stripe.com/tax` in a new tab | `tertiary-button` | — | `gateways.stripe_tax_link` |
| Tax Complete notice | `m3.Text` (`text_tax_complete`) | N-13 | `body-small` | — | — |

### 2.4 Selling destinations

| Element | Theme component | Why this component | Role | `wrap_on` | Tooltip phrase key |
|---|---|---|---|---|---|
| Destinations card | `m3.Card` (`card_destinations`, outlined) | Groups the notices | `surface-card` | mobile | — |
| Customer countries notice | `m3.Text` (`text_customer_countries`) | Every country may buy | `body-small` | — | — |
| Collection points link | `m3.Link` (`lnk_collection_points`) | Opens the stock locations settings, where collection points are set | `tertiary-button` | — | `gateways.collection_points` |

### 2.5 Common

| Element | Theme component | Why this component | Role | `wrap_on` | Tooltip phrase key |
|---|---|---|---|---|---|
| Saved confirmation | `m3.Snackbar` (Python class, in code) | Confirms a save or a completed action | — | — | — |
| Help icon | `components.HelpTooltipComponent` (help entry `settings.gateways`) | The feature's tooltip and help video | — | — | `help.settings.gateways.tooltip` |

## 3. Data

| Element | Table | Column |
|---|---|---|
| Stripe account and status | `payment_config` | `stripe_publishable_key`, `test_mode`, `stripe_connected`, `stripe_connected_at`, `configured_at`, `stripe_account_id`, `stripe_account_country`, `stripe_default_currency`, `stripe_charges_enabled`, `stripe_payouts_enabled`, `stripe_requirements_due`, `stripe_tax_status`, `stripe_tax_registrations`, `stripe_webhook_endpoint_id`, `stripe_terminal_location_ids`, `card_payment_available`, `card_payment_failed_condition`, `stripe_status_checked_at`, `stripe_status_error` |
| Home registration | `business_profile` | `home_tax_registered` |
| Head office address | Stripe Tax settings | Read live through `stripe_service`; not stored |
| Card readers | Stripe Terminal | Read live through `stripe_service`; not stored |
| Secret keys | `vault` | `stripe_secret_key_live`, `stripe_secret_key_test`, `stripe_webhook_secret_live`, `stripe_webhook_secret_test` — never sent to this form (adr-payment-security-boundary-vault) |

## 4. Actions

| Action | Event handler | Server function | Result |
|---|---|---|---|
| Load the form | `form_show` → `load_gateway` | `stripe_service.get_gateway_status` | Refreshes status from Stripe; when a key of the current mode is new, runs the connect sequence (key check, webhook endpoint creation, status); returns statuses only, never a key |
| Save publishable key | `btn_save_publishable_click` | `settings_service` payment-config save path | Saves `stripe_publishable_key`; the secret-column guard applies (adr-payment-security-boundary-vault); audited |
| Enter or replace key | `btn_enter_key_click` | None | `settings.VaultForm` opens at the Stripe entry of the current mode (authenticator code on every open); on return, `load_gateway` runs |
| Re-check now | `btn_recheck_click` | `stripe_service.get_gateway_status` | Status refreshed |
| Switch mode | `sw_live_mode_change` | `stripe_service.set_mode` | After N-15 and a fresh authenticator code: switches when the target mode's conditions pass; otherwise refused with the notice and the switch returns |
| Add card reader | `btn_add_reader_click` | `stripe_service.register_reader` | Creates the Terminal Location if needed and registers the reader |
| Remove card reader | `btn_remove_reader_click` | `stripe_service.remove_reader` | After confirmation, removes the reader in Stripe |
| Disconnect | `btn_disconnect_click` | `stripe_service.disconnect` | After confirmation and a fresh authenticator code: webhook endpoints deleted, Vault entries removed, card payment off, N-11 shown; audited |
| Open links | Link clicks | None | Stripe pages open in a new tab; collection points open the stock locations settings |

## 5. Empty State

| Part | Content |
|---|---|
| Icon | None — the form always shows its cards |
| Heading | None — the connection status shows Not connected |
| Body text | N-01 |
| Primary action | Create a Stripe account, then Enter key |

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

Notices N-01 to N-15 take their English text from `stripe-client-notices.md`, under the phrase keys `stripe.notice.n01` to `stripe.notice.n15`.

| Phrase key | English text |
|---|---|
| `gateways.connection_status` | Stripe connection |
| `gateways.status.ready` | Ready |
| `gateways.status.action_needed` | Action needed |
| `gateways.status.not_connected` | Not connected |
| `gateways.stripe.publishable` | Stripe publishable key |
| `gateways.save_publishable` | Save publishable key |
| `gateways.enter_key` | Enter or replace Stripe key |
| `gateways.recheck` | Re-check now |
| `gateways.stripe_register` | Create a Stripe account |
| `gateways.stripe_dashboard` | Open Stripe Dashboard |
| `gateways.disconnect` | Disconnect Stripe |
| `gateways.live_mode` | Live payments |
| `gateways.card_payment` | Card payments |
| `gateways.card_payment.available` | Available |
| `gateways.card_payment.unavailable` | Unavailable |
| `gateways.add_reader` | Add card reader |
| `gateways.reader_code` | Reader registration code |
| `gateways.reader_address` | Reader address |
| `gateways.remove_reader` | Remove reader |
| `gateways.stripe_tax` | Stripe Tax |
| `gateways.home_registered` | Registered for tax in your country |
| `gateways.stripe_tax_link` | Manage tax in Stripe |
| `gateways.customer_countries` | Customers in every country can buy from you. |
| `gateways.collection_points` | Collection points |
| `gateways.saved` | Payment settings saved. |

## 8. Help Videos

| Process | Help video |
|---|---|
| Connecting Stripe | `master_template` help entry `settings.gateways` — played in the app language |
| Creating a restricted key | `master_template` help entry `gateways.restricted_key` |
| Setting up Stripe Tax | `master_template` help entry `gateways.stripe_tax` |
| Adding a card reader | `master_template` help entry `gateways.card_reader` |

## 9. User Flows

| Flow | Part this form plays |
|---|---|
| UF-02 Owner onboarding | The wizard's step 7 links here to connect Stripe |
| UF-05–UF-10 Bookings, orders and packages | The payments these flows take |
| UF-04 Opening the Vault | The Stripe keys' home |
| UF-44 Trying the demo apps | In demo mode payments run in test mode on Mybizz's test account |
