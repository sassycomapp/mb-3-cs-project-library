---
title: "mb-3-cs-f-055-scope"
updated: "2026-12-19"
doc-id: "mb-99fc1b40"
---
# mb-3-cs-f-055 — Scope

## Purpose

Lets a customer order and pay online for a fixed-price piece of work with no appointment, such as a logo, a report or a plan, and lets the business track it from ordered, to in progress, to delivered, with the customer told at each step and the finished files handed over in the customer portal.

## Parts

- .1 Ordering
- .2 Doing and delivering the work
- .3 Cancellation

## Rules

1. Delivered work is a `unit` service (f-054) sold on a selling-module order (f-040), paid in full at ordering: the order carries the payment, the Paid Invoice, refunds, disputes and the books. This feature tracks the work itself.
2. At ordering the customer writes a brief and may attach files. A consumer in a zone with a cancellation right (f-037) may ask for the work to start within the cancellation period; without that request, work starts only when the period ends.
3. A work order goes from ordered, to in progress, to delivered; it may be cancelled before delivery. The customer is emailed at each change. A team member may reopen a delivered order to in progress to make changes, and deliver again.
4. Delivery carries a message and the finished files; the customer downloads them in the customer portal through short-lived signed addresses. Files are kept for the client's chosen period after delivery (12 months by default), and the customer is told the date.
5. A consumer's cancellation within the period refunds in full before work starts, and the price less the value of the work already given after it starts (f-037). A completed delivery ends the right.
6. A work order is never deleted; every change is recorded with who made it.

## Limits

- No appointments (f-031), no hourly billing (f-057), no customer sign-off workflow or revision rounds beyond reopening. Brief files up to 25 MB each and 10 per order; delivery files up to 1 GB each and 20 per delivery.

## Depends on

- f-008 storage; f-009 personal data; f-016 contacts; f-018 email; f-021 events; f-024 reviews; f-025 customer portal; f-026 acceptances; f-032 refunds; f-036 disputes; f-037 consumer rules; f-040 orders; f-054 services.
