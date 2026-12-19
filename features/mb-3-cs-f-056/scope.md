---
title: "mb-3-cs-f-056-scope"
updated: "2026-12-19"
doc-id: "mb-20371f47"
---
# mb-3-cs-f-056 — Scope

## Purpose

Lets a customer buy a bundle of sessions of one service up front, for example 10 sessions, and use them when booking, with the balance and expiry always visible to the customer and the business.

## Parts

- .1 Packages
- .2 Buying
- .3 Using and returning sessions
- .4 Expiry, changes and cancellation

## Rules

1. A package is a named number of sessions of one service, at one price, valid for a set number of days from purchase. Only `duration` services (f-054) can be packaged.
2. A package is bought on a selling-module order (f-040), online from the service page or added by a team member, and paid in full. The terms shown before purchase state the number of sessions, the expiry and that unused sessions lapse at expiry.
3. When the customer books the package's service, the booking page offers "Use a package session" beside the service's own payment (f-031). The balance is always the sessions bought less the sessions of bookings made with it that are not cancelled, so a cancelled booking returns its session. A no-show uses the session.
4. A session can be used only for a booking that starts before the package expires. The customer is told 14 days before expiry and again at expiry; unused sessions then lapse.
5. A team member may extend a package's expiry or add sessions, with a reason; nothing is overwritten.
6. A consumer who withdraws within the cancellation period (f-037) is refunded in full when no session has been used, and the price less the sessions used at the package's per-session price otherwise.

## Limits

- One service per package. No sharing of a package between customers. No automatic renewal: a recurring plan is Mybizz-Subs's. At most 50 packages on sale.

## Depends on

- f-004 settings; f-009 rate limits; f-016 contacts; f-018 email; f-021 events; f-025 customer portal; f-031 bookings; f-032 refunds; f-033 tax codes; f-034 currencies; f-036 disputes; f-037 consumer rules; f-040 orders; f-054 services.
