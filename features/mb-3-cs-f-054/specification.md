---
title: "mb-3-cs-f-054-specification"
updated: "2026-12-19"
doc-id: "mb-36af77e5"
---
# mb-3-cs-f-054 — Specification

Rule numbers are those of `scope.md`.

## 1. Behaviour

### 1.1 Pricing models (f-054.1)

1. The service form of f-031 (f-031 specification 1.1 step 1) shows Pricing model first. With `duration` it shows the f-031 booking fields. With `unit` it hides meeting types, buffers, travel time, the group flag, resources, minimum notice and booking window, and shows price or "from" text, delivery expectation and the intake form.
2. f-054 registers these checks with f-031 `register_service_check`, so `save_service` refuses them `invalid` with the field named:
   - `duration`: `duration_minutes` 5 to 480 and at least one meeting type or `is_group`;
   - `unit`: `payment_option` `full`; `is_group` False; `meeting_types`, `required_resources` and `duration_minutes` empty;
   - either: a `price`, or a `from_price` text with `price` empty (rule 3); at most 200 services (`limit_reached`).
3. The service's `item_type` is `service` and its `tax_code` comes from f-033's field (f-033 specification 1.1 step 1).
4. Images come from f-029's media library and are registered by f-031 (`services.images`).

### 1.2 The public catalogue (f-054.2)

1. f-054 registers `/services` and `/services/{slug}` with f-027 `register_public_page`, in the menu; active services are in the sitemap.
2. `/services` lists active services grouped by `category` (categories in alphabetical order, services by name within each), each with its first image, the first 155 characters of the description, the price from f-034 `price_in(service, currency, country)` as f-033 displays it (or the `from_price` text), and the duration or delivery expectation. A category filter shows when there are two or more categories.
3. `/services/{slug}` shows the name, description, images (f-029 gallery), video (f-029, after cookie consent per f-027), price, duration or delivery expectation, the practitioners with photo and specialisations, the meeting types, the cancellation terms in words (f-031), and one action:
   - `duration`, one-to-one: Book, into f-031's booking flow with the service chosen;
   - `duration`, group: See sessions, to `/services/{slug}/sessions` (f-031);
   - `unit` with a price: Order, into f-055;
   - `from_price` without a price: Ask for a quote, into the f-020 enquiry form with the service named, which creates the lead with `service_id` (f-016 `create_lead`).
4. Each service page carries its SEO title and description (falling back to the name and the first 155 characters of the description) and schema.org `Service` structured data with the provider, area served and, where a price is set, an `Offer` with price and currency.
5. An inactive service's page answers "This service is no longer offered" with a link to `/services`, and `noindex`. f-031 keeps every service with bookings or orders; there is no delete for them.

## 2. Server functions

| Function | Roles | Inputs | Result | Errors |
|---|---|---|---|---|
| `list_public_services` | Public | Category, visitor country | Services with display prices | — |
| `get_public_service` | Public | Slug, visitor country | Service page data | `not_found` |

Server-only: the service check of 1.1 step 2; the route registrations.

## 3. Data flow

| Data | Read | Written |
|---|---|---|
| `services` (f-031) | Catalogue, service pages, f-043 knowledge | f-031 service form |
| `storefront_prices` (f-034) | Displayed prices | f-034 |

## 4. Integrations

None of its own.

## 5. Security

- Public functions return only public fields: no practitioner contact details, internal rates (`hourly_rate`), `ideal_client` or `qualifying_questions`.

## 6. Text and languages

Service content in the business language; the catalogue's fixed words and actions in the visitor's language (f-006).
