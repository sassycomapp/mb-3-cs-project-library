---
title: "backup-and-recovery"
doc-id: "mb-24b2e108"
updated: "2026-12-24"
---
# Mybizz Consulting Services — Backup and Recovery

What is backed up, how often, to which of the client's buckets, and how a client instance is restored.

**Standard:** [[[default:shared-features/shared-f-008/decisions/adr-client-r2-storage-and-exit-handover]]](C:/dev/project-library-global/shared-features/shared-f-008/decisions/adr-client-r2-storage-and-exit-handover.md)

## What Is Backed Up

| Copy | Holds | Where | Kept |
|---|---|---|---|
| Ubicloud backup | Every client database in the service | Inside Ubicloud | 7 days, with restore to any minute |
| Daily, weekly and pre-release copies | The client's full data | The client's own R2 bucket, in the client's own Cloudflare account | As [[[default:shared-features/shared-f-008/scope]]](C:/dev/project-library-global/shared-features/shared-f-008/scope.md) rules 3 and 4 set out |

While a copy is locked, no key, Mybizz's included, can delete or overwrite it.

Archived rows, email bodies and files already held in the bucket are not copied again. Each nightly copy includes the media files of the tables' media columns, except the media library's images.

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

- **Monthly restore drill:** a scratch instance on the client's own server restores that client's latest nightly copy into a scratch database in Mybizz's database service, its row counts are compared with the copy's manifest, and the scratch instance and database are removed (`mb-5-mgmt` f-073).
- **Lock test:** an attempt to delete a locked copy under `backups/` must fail (test RL-18).
- **Rebuild test:** before the first paying client, the rebuild restores the test client instance in another region.

