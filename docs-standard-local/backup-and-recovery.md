---
title: "backup-and-recovery"
doc-id: "mb-24b2e108"
updated: "2026-12-16"
---
# Mybizz Consulting Services — Backup and Recovery

What is backed up, how often, to which of the client's buckets, and how a client instance is restored.

**Standard:** [[[default:shared-features/shared-f-008/decisions/adr-client-r2-storage-and-exit-handover]]](C:/dev/project-library-global/shared-features/shared-f-008/decisions/adr-client-r2-storage-and-exit-handover.md)

## What Is Backed Up

| Copy | Holds | Where | Kept |
|---|---|---|---|
| Ubicloud backup | Every client database in the service | Inside Ubicloud | 7 days, with restore to any minute |
| Daily copy | The client's full data | The client's own R2 bucket, under `backups/daily/`, in the client's own Cloudflare account | The last 7, each locked for 7 days |
| Weekly copy | The client's full data | The same bucket, under `backups/weekly/` | The last 4, each locked for 28 days |
| Pre-release copy | The client's full data | The same bucket, under `backups/daily/` | As a daily copy |

While a copy is locked, no key, Mybizz's included, can delete or overwrite it.

The client's files, archived rows and email bodies already live in its R2 bucket and are not copied again.

## Schedule

- Ubicloud backs up the database service continuously.
- Each client instance copies its data to its R2 bucket every night, and again before each release.
- Mgmt checks every day that each client's nightly copy arrived, with the right date and a plausible size, and messages David when one is missing.

## Restoring

- **One client, recent loss:** restore the client's database from Ubicloud's backup to the minute before the loss.
- **One client, older loss or a damaged Ubicloud backup:** restore the client's database from its latest good nightly copy.
- **A failed application server:** Mgmt's **Rebuild server** action replaces the server and recreates its clients' containers; no data is lost.
- **The whole database service:** Mgmt's **Rebuild** action restores every client into a new database service from each client's nightly copy ([[[default:specifications-global/spec-deployment|Deployment Specification]]](C:/dev/project-library-global/specifications-global/spec-deployment.md) section 10). At most 24 hours of data is lost when the nightly copy is used.

## Testing the Restore

- **Monthly restore drill:** the test client instance restores one client's nightly copy into a scratch database, compares its row counts with the source, deletes the scratch database and reports the result to Mgmt.
- **Lock test:** an attempt to delete a locked copy under `backups/` must fail (test RL-18).
- **Rebuild test:** before the first paying client, the rebuild restores the test client instance in another region.

