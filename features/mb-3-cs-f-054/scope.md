---
title: "mb-3-cs-f-054-scope"
updated: "2026-12-19"
doc-id: "mb-2ca0973c"
---
# mb-3-cs-f-054 — Scope

## Purpose

Presents a consulting or service business's services to its visitors and lets each be bought the way it is delivered: booked as a time slot, booked as a place in a group, or ordered as delivered work. The `services` table, its editing and booking are f-031's; this feature adds the deliverable pricing model's rules and the public catalogue.

## Parts

- .1 Pricing models
- .2 The public catalogue

## Rules

1. A service is priced by time (`duration`: a price per session of a set length, which creates calendar slots) or by deliverable (`unit`: a price per piece of work, such as a logo, with no slot).
2. A `duration` service is booked through f-031, one-to-one by meeting type or as places in a group session. A `unit` service is ordered and paid in full at ordering (f-055); it has no meeting types, practitioner slots, group sessions or resources.
3. A service may show its price as an exact amount or as the client's "from" text (for example "from £300"); a `unit` service with a "from" price is ordered after a quote (f-017), not directly.
4. The catalogue lists the active services by category, each with its image, short description, price as the visitor's currency displays it, and duration or delivery expectation. Each service has its own page with its description, images, video, practitioners, meeting types, price and one action: Book, See sessions, Order or Ask for a quote.
5. An inactive service is hidden from the catalogue and its page answers "no longer offered"; a service with bookings or orders is never deleted.

## Limits

- At most 200 services. No marketplace of other businesses' services. Packages are f-056; time billed after the work is f-057.

## Depends on

- f-017 quotes; f-020 enquiries; f-027 website; f-029 media; f-031 services and booking; f-033 tax codes; f-034 currencies; f-055 orders for delivered work.
