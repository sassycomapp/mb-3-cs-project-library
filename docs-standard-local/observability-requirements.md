---
title: "observability-requirements"
doc-id: "mb-4a65dade"
updated: "2026-12-24"
---
# Mybizz-CS — Observability Requirements

What the application logs, measures and alerts on, and how long logs are kept.

**Standard:** [[[default:specifications-global/spec-observability]]](C:/dev/project-library-global/specifications-global/spec-observability.md)

**Authority:** [[[default:adr-global/adr-observability-architecture|Observability Architecture]]](C:/dev/project-library-global/adr-global/adr-observability-architecture.md) ADR, [[[default:shared-features/shared-f-012/decisions/adr-mybizz-management-visibility|mb-5-mgmt Visibility and Control]]](C:/dev/project-library-global/shared-features/shared-f-012/decisions/adr-mybizz-management-visibility.md) ADR. Where a technical fact here differs from `mb-3-cs-architecture-reference.md`, the architecture reference is correct.

**Model:** each client instance records its own health, errors and audit trail in its own data tables and pushes a heartbeat and a usage report to Mgmt on a schedule. Mgmt never polls instances; its HTTP endpoints on each instance are for control and on-demand checks. No external monitoring tool is used. Anvil's App Logs, CPU and memory views, and profiling remain in use for investigating a single instance.

---

## Logging

### Structured logging

Every server function logs through `logging.getLogger(__name__)`, configured once in `server_shared/logging_config`, as one JSON object per message with these fields:

| Field | Content |
|---|---|
| `timestamp` | ISO 8601, UTC |
| `level` | DEBUG, INFO, WARNING, ERROR, CRITICAL |
| `function` | The calling server function |
| `error_type` | Exception class name (empty when no error) |
| `error_message` | Exception message (empty when no error) |
| `user_id` | The signed-in user's row id, or empty |
| `request_id` | A UUID generated per request, carried through every log line of that request |

```python
logger = logging.getLogger(__name__)
logger.info("payment_recorded", extra={"function": "record_payment", "invoice_id": invoice.get_id(), "request_id": request_id})
```

### Rules

- Function entry and exit at DEBUG, with argument names and row ids only, never values.
- Every call to an outside service (gateway, Amazon SES, R2, Mgmt) at INFO, with its duration.
- Every caught and re-raised exception at ERROR, and written to `error_log`.
- Never logged: what [[[default:shared-features/shared-f-009/scope]]](C:/dev/project-library-global/shared-features/shared-f-009/scope.md) rule 4 lists.

### Log levels

| Level | Use |
|---|---|
| DEBUG | Detail for development; off in client instances |
| INFO | Normal operation and outside-service calls |
| WARNING | Unexpected but handled: a retry, a refused duplicate webhook |
| ERROR | A failed operation the user or Owner must know about |
| CRITICAL | A failure that stops the instance working: Vault unreadable, database unavailable |

---

## Metrics

### The log tables

| Table | Written by | Holds |
|---|---|---|
| `health_log` | `server_management/heartbeat_tasks`, every 15 minutes | Status, release version, schema fingerprint, background task status (last run, success or failure per task) |
| `error_log` | Every server module, through `server_shared/logging_config` | Uncaught and re-raised exceptions: function, type, message, severity, user, resolved flag |
| `activity_log` | Every server module | The audit trail (f-001) |

All three are written by server functions only; no client code writes to them. `activity_log` is this project's audit table: the standard calls it `audit_log`.

### Business metrics (pre-computed)

Dashboards and reports read summary tables, never compute on page load ([[[default:adr-global/adr-data-access-patterns|Data Access Patterns and Query Limitations]]](C:/dev/project-library-global/adr-global/adr-data-access-patterns.md) ADR). The tasks and their schedules are in `spec-client-app-and-deploy` section 6 and `mb-3-cs-architecture-reference.md` section 2.

The summary tables and the feature that owns each are in [[[default:shared-features/shared-f-005/specification]]](C:/dev/project-library-global/shared-features/shared-f-005/specification.md) sections 1.1 and 3.

| Table | Holds |
|---|---|
| `campaign_metrics` | Emails sent, delivered, clicks, unsubscribes, bounces, complaints, conversions and revenue, per campaign, per day |

---

## Alerts

### In the instance (to the Owner)

| Condition | Alert |
|---|---|
| Every Vault event | Email to every Owner (f-002 rule 10) |
| A failed nightly storage step, or a failing channel | The Dashboard's errors card (f-005); a failed storage step also raises a `backup_failed` item (f-049) |
| A DNS record of the client's domain no longer live | Notice on the Dashboard and in Settings → Domain |
| A webhook that could not be applied | The event stays in `webhook_log` with its error and is retried every 5 minutes; the error is counted in the heartbeat to Mgmt |

### In Mgmt (to Mybizz)

Mgmt shows every client instance on one dashboard: last heartbeat, release version, background task health, error count and last error, usage against the account's limits, email volume, bounce and complaint rates, billing status, open tickets.

**Critical — act now:**
- No heartbeat from an active instance for 30 minutes (two missed heartbeats); Mgmt's status endpoint reports a fault, which UptimeRobot emails to Mybizz.
- The same server error repeating past the threshold of f-012.
- The same background task failing 3 times within 24 hours.
- A support ticket of type problem that stops a client's business, unacknowledged after 4 business hours, counted 09:00 to 17:00 UK time every day (f-007).
- A client's SES tenant paused by its reputation policy: Mgmt notifies the client and Mybizz.
- Either CloudWatch alarm on Mybizz's SES account: bounce rate above 4% or complaint rate above 0.08%.
- A client reaching any hard limit of [[[default:adr-global/adr-fair-use-limits]]](C:/dev/project-library-global/adr-global/adr-fair-use-limits.md).
- A container at 2 GiB above 80% of its memory.
- A nightly copy missing, or a monthly restore drill failed.
- A client domain not resolving or its certificate invalid.

**Warning — watch:**
- More than 10% of at least 10 card payments failing in one day.
- An instance's release version differs from `master_template`'s current release.
- A container resized to 2 GiB, or the database service resized at 60 clients ([[[default:shared-features/shared-f-011/decisions/adr-automatic-resizing]]](C:/dev/project-library-global/shared-features/shared-f-011/decisions/adr-automatic-resizing.md)) (f-011).
- A client reaching any warning level of [[[default:adr-global/adr-fair-use-limits]]](C:/dev/project-library-global/adr-global/adr-fair-use-limits.md).
- A client domain's registration expiring within 30 days.
- A demo app's nightly reset failed (f-014).
- A background task running longer than twice its usual time.

**At-risk:** the conditions of [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-073/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-073/scope.md) rule 10.

---

## Heartbeat to Mgmt

- Sent every 15 minutes by `server_management/heartbeat_tasks`, as an HTTP POST to Mgmt with the instance's Bearer token ([[[default:specifications-global/spec-api-specification|API Specification (HTTP Endpoints)]]](C:/dev/project-library-global/specifications-global/spec-api-specification.md)).
- Contents: release version, schema fingerprint, errors and task failures in the last 15 minutes, the background tasks running, database size, last team sign-in, events waiting and dropped, account state (f-012 specification 1.5).
- AI and voice spend is counted by Mgmt's AI and voice gateway, not sent by the instance.
- The daily usage report adds: row count, data table storage, emails sent and received, heavy-job activity, last team-member sign-in, last booking date.
- No customer personal data is sent to Mgmt. Neither the heartbeat nor the usage report contains names, emails, or the content of any record.
- A heartbeat that cannot be delivered is not queued; the next one carries the current figures (f-012).

---

## Log Retention

| Record | Kept in the instance | Then |
|---|---|---|
| `activity_log` (audit) | 30 days | Moved to the client's R2 bucket nightly (f-008); kept as f-001 rule 22 sets |
| `health_log` | 30 days | Deleted |
| `error_log` | 90 days | Deleted |
| `webhook_log` rows | 30 days | Moved to the client's R2 bucket nightly (f-008), kept 10 years |
| `email_messages` bodies | 90 days | Moved to the client's R2 bucket nightly; the row stays as an index |
| Webhook payloads | — (never in the tables) | R2, for 10 years |
| Anvil App Logs | As Anvil keeps them | — |

Retention clean-up runs with the nightly storage run (f-008). A client's R2 records are in the client's own Cloudflare account and stay there when the client leaves (`integration-architecture.md`, Offboarding).

---

*End of file — Observability Requirements*
