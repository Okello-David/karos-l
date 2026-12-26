# Live Data Reset — Executed

**Executed:** 2026-08-25, 20:08–20:13 UTC. **Operator:** interactive session (David), executed via temporary SSH access to `karosl-staging-ec2`, approved plan in `docs/LIVE_DATA_RESET_PLAN.md`. **Result: success.**

This document is the durable record of the cutover — the audit log itself was deliberately not modified (see "Audit-log treatment" below), so this file is what marks the dividing line between pre-live testing/demo activity and real operations.

## Pre-reset verification

A live `reset_live_data --dry-run` was run first and compared against the approved plan. It found two material differences, both investigated via the audit log and resolved before proceeding — documented in the "Addendum — Live Re-Verification (2026-08-25)" section of `docs/LIVE_DATA_RESET_PLAN.md`:

1. The `RDS-MIGRATION-TEST-DELETE-ME` property had zero child sections/units, not one as originally documented (a naming-collision error in the earlier `docs/LIVE_DATA_AUDIT.md`).
2. Two additional test-pattern verification chains (`AUDIT-TEST DELETE-ME`, `V1-LAUNCH-TEST DELETE-ME`) existed, created 2026-08-20 and 2026-08-24 respectively — after the original audit's evidence cutoff. Audit log confirmed both were textbook create→assign→pay→checkout→archive verification chains by `karosadmin`, not real data. Reviewed and approved for deletion as an explicit, targeted exception (handled separately from the general classifier, see below).

No real client data was found at any point. Zero UNKNOWN rows remained once the two exception chains were addressed.

## Pre-reset backup

- **S3 key:** `database/karosl_db_2026-08-25_200844.sql.gz`
- **Timestamp:** 2026-08-25 20:08:44–20:08:48 UTC
- **Size:** 12,808 bytes compressed (82,837 bytes / 21 tables uncompressed)
- **VersionId:** `o9UYrVtAldae5IxblaahXiJ_Jn5xeLZ.`
- **Encryption:** AES256, confirmed via independent `head-object` check (not just the backup script's own report)
- **Verification:** downloaded independently and gzip-integrity-checked (`gzip -t`) — valid, uncorrupted archive
- **Restore path:** `./scripts/restore-from-s3.sh --key=database/karosl_db_2026-08-25_200844.sql.gz` — restores into a disposable database only, never the live one

## Records removed

**Exception chains (targeted, explicit deletion, before the general reset):** 2 receipts, 2 payments, 2 occupancies, 2 students (`AUDIT-TEST DELETE-ME` id 25, `V1-LAUNCH-TEST DELETE-ME` id 26), deleted in one transaction in FK-safe order (Receipt → Payment → Occupancy → Student).

**General reset (`reset_live_data --confirm`):**

| Model | Removed |
|---|---|
| Receipts | 15 |
| Payments | 15 |
| Occupancies | 16 |
| Students (occupants) | 18 |
| PricingRule | 0 |
| Units | 13 |
| Sections | 5 |
| Properties | 5 |

**Total across both steps:** 17 receipts, 17 payments, 18 occupancies, 20 students, 0 pricing rules, 13 units, 5 sections, 5 properties.

## Records retained

Nothing — every business-table row present before the reset was classified DEMO, TEST, or (for the two exception chains) explicitly reviewed and approved. No real client data existed to retain.

## Users retained / deleted

- **Retained:** `karosadmin` (id 1, superuser, active) — the production administrator. Verified functional post-reset (see below).
- **Deleted:** none. No demo/test user accounts existed on the live database.

## Audit-log treatment

**Preserved entirely, untouched.** `reset_live_data` never imports or queries `AuditLog`; the two targeted exception deletions were likewise plain ORM deletes with no audit-log interaction. Audit log row count: 60 (as of immediately after the reset). No entries were added, modified, or removed as part of this operation. Historical audit entries — including everything before this reset — reflect pre-live testing and demo activity; this document is the record of where that ends.

## Post-reset counts

All 8 business tables: **0** (Properties, Sections, Units, PricingRule, Students, Occupancies, Payments, Receipts). Users: **1** (`karosadmin`, unchanged). Audit log: unchanged. PK sequences: **not reset** — e.g. `properties_property_id_seq` remained at `8` (the last ID ever used), confirmed by creating a fresh verification property immediately after, which correctly got id `9`.

## Application verification

- `GET /api/health/` → `200 OK`, `{"status":"ok","database":"ok"}`
- `POST /api/auth/login/` with a deliberately wrong password for `karosadmin` → `400`, `"Invalid username or password."` — confirms the account and endpoint are live (a real login was not attempted, to avoid handling the admin's actual credentials)
- Authenticated (via the admin's existing API token) checks: `GET /api/admin/properties/` → `[]`, `GET /api/occupants/` → `count: 0`, `GET /api/payments/` → `count: 0`, `GET /api/occupancy/summary/` → all zeros, `GET /api/admin/users/` → exactly `karosadmin`
- Write-path proof: created one clearly-marked temporary property (`POST-RESET-VERIFICATION DELETE-ME`, code `PRVDM`, id `9`), confirmed it appeared via the API, then removed it (hard delete) and confirmed the list returned to `[]`. No verification records were left behind.
- `python manage.py migrate --check` → exit `0`, clean
- RDS: `available`. CloudWatch: all 7 alarms `OK` (`backup-failed`, `high-cpu`, `low-disk`, `rds-high-connections`, `rds-high-cpu`, `rds-low-storage`, `status-check-failed`).

## Post-reset baseline backup

- **S3 key:** `database/karosl_db_2026-08-25_201307.sql.gz`
- **Timestamp:** 2026-08-25 20:13:07–20:13:09 UTC
- **Size:** 9,952 bytes compressed
- **VersionId:** `jCYAUcB8LXKsEHGSypqflkNoTIKmVy67`
- **Encryption:** AES256, independently verified

This backup is the clean baseline for the start of real business operations — the first restore point that contains zero test/demo data.

## Infrastructure hygiene

Execution required temporary SSH access (the EC2 instance's security group normally allow-lists only the admin workstation's IP). A `/32` rule for the operating session's IP was added immediately before use and revoked immediately after — both the addition and removal are visible in the AWS CloudTrail/security-group event history. No other AWS infrastructure was created, modified, or deleted.

## Confirmation

KarosL's live database contains zero test, demo, or dummy records as of this reset. The production administrator account is intact and verified functional. The application is confirmed able to create real records (write path proven, verification record removed). The environment is ready for real business records.
