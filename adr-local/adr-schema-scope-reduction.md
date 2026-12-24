---
title: "adr-schema-scope-reduction"
doc-id: "mb-d146fc2b"
updated: "2026-12-24"
---
# Schema Scope — Tables In and Out of a Mybizz-CS Client Instance

**Status:** Superseded by [[[default:docs-platform/project-suite-scope/mybizz-suite-design]]](C:/dev/project-library-global/docs-platform/project-suite-scope/mybizz-suite-design.md) section 4.2
**Date:** 2026-10-31

---

## Context

A Mybizz-CS client instance holds only the tables its features need (the features of `mb-3-cs-concept.md` section 7). Every table is a maintenance cost: Anvil cannot change a schema by code, so each table and column has to be kept by hand in App 1, App 3 and every client instance (`deployment-procedures.md`, Schema Migration). Some data a business might hold is either out of the product's scope or kept elsewhere: in Mgmt, in the client's R2 bucket, or in an existing table.

---

## Decision

**A client instance holds exactly the tables listed in `authoritative-schema.md`, and no others.** That document is the single home of the table list.

### Tables that are not part of a client instance

| Table | Reason |
|---|---|
| `tickets`, `ticket_messages` | Support tickets and their replies are held by Mgmt, the Mybizz management app (f-007); the instance sends a Help message and reads replies through the management endpoints. Clients' own customers have no ticket system; they use the contact form |
| `kb_articles`, `kb_categories` | A knowledge base is out of scope (concept section 14); in-app help is tooltips that open help videos (f-006), held in `master_template` |
| `events`, `event_registrations` | Events management is out of scope (concept section 14); a class or workshop is a group session (`group_sessions`, f-031) and an event sign-up is an Event Registration landing page (f-028) |
| `backups` | Backups are written to the client's own R2 bucket (f-008); no table records them |
| `translations` | Screen text in five languages is code in `master_template` (`shared/translations/`), so every client receives new and corrected translations with each release (f-006) |
| `customers` | Every person is one row of `contacts` ([[[default:adr-global/adr-single-contacts-table\|Single Contacts Table]]](C:/dev/project-library-global/adr-global/adr-single-contacts-table.md) ADR) |

### Tables that are part of a client instance for these reasons

| Table | Reason |
|---|---|
| `reviews`, `testimonials` | Reviews and testimonials are a feature (f-024) |
| `resources` | Rooms and equipment are booked with an appointment where a service needs them (f-031). Practitioners are not resources: a practitioner is a user with `is_practitioner` set, linked as `practitioner_id` |
| `expenses`, `expense_categories` | Built-in accounts are a feature (f-035) |
| `companies`, `quotes`, `quote_items` | Sales is a feature (f-017) |
| `email_addresses`, `email_messages`, `email_suppressions` | The Team Inbox and email are a feature (f-018) |
| `sample_rows` | The record of the sample data, so that clearing it removes only sample rows |
| `policies`, `policy_clauses`, `clause_library`, `consents` | The client's policies and Mybizz's suggested clauses, and every cookie choice and acceptance is recorded (f-026, f-009) |
| `notifications`, `user_preferences`, `delivery_logs` | The notification engine every client instance inherits (`spec-mastertemplate-notification-system`) |

### Rule for any new table

A table is added to a client instance only when a feature in `mb-3-cs-concept.md` needs it, and only through `authoritative-schema.md` and `schema-migration-log.md`.

---

## Consequences

- The schema holds 71 tables, each traceable to a feature.
- Support data never enters a client's database, and a client's customer data never enters Mgmt (reference section 3).
- Adding a table is a deliberate schema change with a migration plan, applied by hand to App 1, App 3 and every client instance.

---

*End of `adr-schema-scope-reduction` ADR*
