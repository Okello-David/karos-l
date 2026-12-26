# Project State

## Live Data Reset for Go-Live (2026-08-25)

Executed the live data reset flagged as pending after the v1.0.0 launch review. Full record:
`docs/LIVE_DATA_RESET.md`; the approved proposal (with a live-verification addendum) is
`docs/LIVE_DATA_RESET_PLAN.md`.

- **A read-only proposal was reviewed and approved first**, then re-verified live via a new tool
  (`backend/apps/core/management/commands/reset_live_data.py`, classify-then-delete, `--dry-run`/`--confirm`,
  6 tests) before anything was deleted. The live re-check found two things the desk-audit-based proposal
  had gotten wrong or missed — a naming-collision error in the earlier `LIVE_DATA_AUDIT.md`, and two
  test-pattern verification chains created after that audit's evidence cutoff — both investigated via the
  audit log and resolved as an explicit, human-reviewed exception before the general reset ran.
- **Fresh S3 backups taken before and after** (`database/karosl_db_2026-08-25_200844.sql.gz` pre-reset,
  `database/karosl_db_2026-08-25_201307.sql.gz` post-reset), both independently verified — non-zero size,
  AES256-encrypted, downloadable and gzip-integrity-checked — beyond the backup script's own checks.
- **Removed**: 17 receipts, 17 payments, 18 occupancies, 20 students, 13 units, 5 sections, 5 properties —
  the entire demo dataset (`Kikoni Heights`/`Wandegeya Court`) plus every archived `AUDIT-TEST`/
  `RDS-MIGRATION-TEST`-pattern record. **Retained**: `karosadmin` (the only user account), the entire audit
  log (60 rows, untouched), and all AWS infrastructure. PK sequences were not reset.
- **Verified post-reset**: health endpoint, login endpoint, all business endpoints return an empty/zero
  state, admin surface works, a write-path proof (create + hard-delete one clearly-marked temporary
  property) succeeded, migrations report clean, RDS available, all 7 CloudWatch alarms OK.
- **The database now holds zero test/demo/dummy records.** Ready for the client's first real property and
  occupant.

## Version 1.0 Launch and Operational Handover sprint (2026-08-24)

Fourth and final same-day sprint — packaged the day's work (permission-gap fix, RBAC hardening,
operational cleanup, all below) into a versioned v1.0 release with full documentation handover.

- **New docs**: `docs/V1_RELEASE_SCOPE.md` (exact in/out feature list, corrected one stale claim — reports
  are live, despite an outdated `docs/BUG_QUEUE.md` note saying otherwise), `docs/GO_LIVE_CHECKLIST.md`
  (every item cites its evidence — live check, code citation, or dated prior audit), `docs/USER_GUIDE.md`
  (non-technical, using exact UI text traced from the actual components), `docs/ADMIN_RUNBOOK.md`
  (task-oriented operator index), `docs/LIVE_DATA_AUDIT.md`, `docs/releases/v1.0.0.md`.
- **Live-data audit performed**: restored the actual latest S3 backup into a disposable database (read-only,
  the proven DR-sprint pattern — this environment has no write path to the live database). Found: 2 real/
  demo properties and 16 demo occupants (intentional seed data for the client's review, not stray test
  data), and 3 already-archived, clearly-labeled `AUDIT-TEST`/`RDS-MIGRATION-TEST` records from prior audit
  passes. No unknown/ambiguous records. Cleanup SQL documented, not executed (no live DB write access from
  this environment).
- **Phase 8 live workflow test — performed and fully verified, not skipped.** The user connected the
  Chrome extension and logged in as `karosadmin`; a full controlled pass (register → assign to unit →
  record payment → view receipt PDF → check balance → checkout → archive) was driven live against the real
  staging app, using the established `..._DELETE-ME` test-data labeling convention. Every step confirmed
  correct both visually and via the audit log (exact order, correct actor/timestamps), including the
  over-capacity unit-blocking UI and the single-toast behavior for both payment and occupancy actions
  (confirming this session's earlier toast-duplication fix works live). Test record fully cleaned up
  (checked out, archived) afterward.
- **Versioning**: no `VERSION` file, no git tags, and `frontend/package.json` was still at the placeholder
  `0.0.0` before this sprint — all confirmed via direct inspection, all created/bumped to `1.0.0` this pass.
  Git tag `v1.0.0` created locally; pushing it is a separate confirmation.
- **Verdict: READY WITH LIMITATIONS** — see `docs/GO_LIVE_CHECKLIST.md` and `docs/V1_RELEASE_SCOPE.md` §6
  for the full, ranked list of known, bounded, already-tracked limitations. None are blockers for a
  demo/review-stage launch.

## Operational Cleanup and Observability sprint (2026-08-24)

Infrastructure/operations hygiene sprint, third of three same-day sprints (after the permission-gap fix and
RBAC hardening, both below). Every finding backed by a live AWS CLI check or a full file read during
planning, not assumed from memory.

- **RDS monitoring added**: 3 new CloudWatch alarms (`karosl-staging-rds-low-storage`,
  `-rds-high-cpu`, `-rds-high-connections`), thresholds chosen from real 24h metric data pulled
  immediately beforehand, wired to the existing SNS topic. **Verified end-to-end**, not just created: one
  alarm was manually forced into `ALARM` via `aws cloudwatch set-alarm-state`, confirmed via
  `describe-alarm-history` that the SNS publish action `Succeeded`, then reset to `OK`. Total alarms: 7.
  See `docs/CLOUDWATCH_MONITORING.md`.
- **SNS re-confirmed live** (`aws sns list-subscriptions-by-topic`, real ARN, not `PendingConfirmation`) —
  no action needed, no duplicate subscription created.
- **Obsolete SSH CI/CD infrastructure retired**: `scripts/ci-deploy-entrypoint.sh` deleted (confirmed dead
  — zero references in any current workflow); `EC2_DEPLOY_KEY`/`EC2_USER` GitHub Secrets deleted (confirmed
  zero remaining references anywhere in the repo first). `EC2_HOST` deliberately kept — still actively read
  by the `smoke-test` job. **Known limitation**: the old key's `authorized_keys` line on the EC2 instance
  itself could not be verified/removed from this environment (no SSH reachability here, correctly, per the
  security group's `/32` restriction) — manual follow-up noted for the account owner.
- **Old PostgreSQL container: left untouched.** Validation window (7 days from the 2026-08-19 RDS cutover)
  closes 2026-08-26 — **2 days remained** as of this sprint. Per the documented plan, not removed; revisit
  on/after 2026-08-26.
- **Two small, real bugs found and fixed while investigating the brief's literal asks, not just the asks
  themselves**:
  - `scripts/recover-staging.sh`'s container-recreation step omitted the CloudWatch/RDS compose overlays
    that `deploy-staging.sh`/`rollback-staging.sh` both correctly include — a real risk that a future
    recovery, if triggered while RDS is live, would silently regress the database connection back to the
    old local container and drop CloudWatch log shipping. Fixed with the same conditional overlay logic
    already used elsewhere.
  - The known payment-recording double-toast bug (`docs/PRODUCTION_READINESS_REVIEW.md`) was root-caused
    precisely: `OccupantDetail.jsx`'s parent callback duplicated a toast `RecordPaymentDialog` already
    fires. The identical pattern also existed for occupancy assignment, same file — fixed both. New
    regression test (`frontend/src/test/OccupantDetail.test.jsx`), verified it actually catches the bug by
    temporarily reintroducing it and confirming the test fails, then restoring the fix.
- **`.env.example` drift fixed**: added `DB_SSLMODE` (previously entirely absent despite being required for
  the RDS connection); replaced a stale pre-RDS "Database" comment block.
- **Backup JSON exports reviewed**: confirmed still a live, working, Super-Admin-gated feature, not
  obsolete — proposed (not implemented) an optional future S3 mirror. 153 stale git-tracked backup JSON
  files (predating a 2026-07-29 `.gitignore` fix) untracked via `git rm --cached` — files remain on disk.
- **Cost review**: already lean — no NAT Gateway, no load balancer, no unused Elastic IP, minimal EBS/log
  storage. Nothing found requiring action. The unrelated `dc-intern-backend` instance/EIP confirmed present
  but not touched, per explicit scope.
- **Testing**: full backend suite green, frontend lint/test/build green including the new regression test,
  full CI/CD pipeline re-verified end-to-end post-secret-removal.

## RBAC hardening sprint (2026-08-24)

Follow-up sprint on top of the same-day permission-gap fix (below) — a formal 3-role authorization model,
requested as its own dedicated audit. Full record: `docs/ARCHITECTURE_DECISIONS.md` (4 dated decisions) and
`docs/SECURITY_HARDENING.md` (endpoint-to-permission map, testing summary, known limitations).

- **Critical finding and fix**: `AdminUserViewSet` (full user-account management, including password
  resets) required only `IsPropertyManager`, not `IsSuperAdmin`. Because its update path has a writable
  `password` field, this meant any Property Manager could reset any account's password — including a
  superuser's — and log in as that account. A live privilege-escalation path, unrelated to the earlier
  same-day permission-gap fix. Fixed: now requires `CanManageUsers` (`IsSuperAdmin`). See
  `docs/ARCHITECTURE_DECISIONS.md` AD-002, `docs/BUG_QUEUE.md`.
- **Formal RBAC matrix**: Super Administrator / Property Manager / Staff, documented against what the
  codebase's existing primitives (superuser flag, "Property Manager" Django group) actually enforce — not
  invented roles. Named, per-capability permission classes (`CanManageProperty`, `CanRecordPayment`, etc.,
  in `backend/apps/core/permissions.py`) replace raw role-name references at every viewset call site.
- **Property-level scoping**: confirmed no `User`↔`Property` data model exists — documented as a known
  limitation rather than built this sprint (every Property Manager is org-wide trusted today; KarosL is
  single-organization multi-property, not multi-tenant SaaS). Flagged as a future product decision if
  delegated managers are ever needed. See `docs/ARCHITECTURE_DECISIONS.md` AD-003/AD-004.
- **Real regression caught and fixed during this pass**: `OccupancyViewSet.summary` (the Dashboard's core
  stats) had been accidentally swept into the Property-Manager-only gate during the earlier permission-gap
  fix, which would have broken the landing page for every Staff-tier user. Split out to stay
  `IsAuthenticated` via a per-action `get_permissions()` override.
- **Testing**: new `AuthorizationMatrixTests` (`backend/apps/core/tests.py`) — cross-role coverage,
  explicit elevation-prevention tests, and ID-substitution tests (a real object ID doesn't bypass a
  permission check, including the AdminUserViewSet password-reset path specifically). Full backend suite:
  **281/281**. Frontend: 52/52 tests, lint clean (pre-existing warnings only), build clean.
- **Frontend permission alignment**: Administration's Users/Audit tabs, and the Occupants/Payments/
  Administration/Backup nav items, hidden from users who can't access them — UX only, backend remains
  authoritative. New `frontend/src/utils/permissions.js`.

## Disaster recovery & incident response sprint (2026-08-24)

Full DR/IR pass, requested as its own dedicated sprint per `docs/RELEASE_PLAN.md`'s own recommendation
("run a real, timed disaster-recovery drill — RPO is evidenced but RTO is not yet measured"). Full record:
`docs/DISASTER_RECOVERY.md`, with 7 procedural runbooks in `docs/runbooks/`. **Posture: YELLOW** — real
recovery mechanisms exist and one was proven end-to-end this pass, but real gaps remain (below).

- **Permission gap fixed** (separate piece of work, same day): `IsAuthenticated | IsPropertyManager`'s
  no-op OR — the sole remaining blocker from the 2026-08-20 audit — is now fixed. Write-capable endpoints
  (occupants, occupancy, payments) require `IsPropertyManager`; read-only endpoints simplified to
  `IsAuthenticated`. Full backend suite: 260/260. See `docs/BUG_QUEUE.md`.
- **Real recovery test executed and measured, not just described**: S3 `pg_dump` backup restored into a
  disposable local PostgreSQL database (never the live database, never the dev database), verified at both
  the raw-SQL and Django-ORM layers across all 9 required record types (properties, sections, units,
  occupants, occupancies, payments, receipts, audit log, users). **Restore itself: 15 seconds. Full
  verification: under 1 minute.** This is the first empirically-measured RTO figure this project has had.
- **RPO confirmed at ≈24h worst case** — evidenced by real S3 backup objects present for every day
  2026-08-19 through 2026-08-24 at the documented `02:30 UTC` cadence, not just the documented schedule
  taken on faith.
- **Real gap found: RDS-native point-in-time-recovery is untested.** Testing it would require provisioning a
  temporary second RDS instance, which was deliberately not done without asking first — the S3 `pg_dump`
  path (tested, proven) is the one with real evidence behind it; RDS's own PITR remains a documented AWS
  platform capability, not a proven procedure for this application.
- **Real gap found: no alarm exists for the backup timer silently stopping** (as opposed to failing, which
  *is* alarmed and was proven to fire during the 2026-08-20 audit). This is the single highest-likelihood
  "you wouldn't find out" risk surfaced by this pass.
- **Real gap confirmed: `.env` secrets (`SECRET_KEY`, RDS password) exist only as hand-typed values on the
  EC2 instance, with no second copy anywhere.** If the instance is lost, these must be rotated, not
  recovered. Highest-impact single gap this pass found; a Secrets Manager/SSM migration (already the
  documented "later" plan in `docs/AWS_DEPLOYMENT_PLAN.md`) is the clear next step, not implemented this
  pass (new AWS service integration was out of scope for a DR-documentation sprint).
- **Net-new security-incident-response runbook** (`docs/runbooks/06-security-incident.md`) — this repo had
  zero prior documentation for account/credential compromise or suspicious database activity. Covers 5
  scenarios (application account, SSH, GitHub, AWS credentials, suspicious DB activity). Untested against a
  real incident, as expected for a first pass. One concrete finding: the unused `EC2_DEPLOY_KEY` GitHub
  Secret (dead since the self-hosted-runner pivot) should be retired, not just flagged again.

## Production-readiness audit and hardening (2026-08-20)

Full audit — architecture, security, database, backups, monitoring, CI/CD, cost, failure modes, RPO/RTO —
against the live pilot, requested as a dedicated review rather than a feature pass. Full record:
`docs/PRODUCTION_READINESS_REVIEW.md`. **Verdict: READY WITH LIMITATIONS**, not a vague hedge — two named,
fixable blockers (below), everything else genuinely solid.

- **Real bug found and fixed**: `backend/config/settings_production.py` — believed to enforce
  `DB_SSLMODE=require` on the RDS connection per `docs/RDS_MIGRATION.md` — was never actually loaded
  (`DJANGO_SETTINGS_MODULE` always resolves to `config.settings`). Fixed by porting the same OPTIONS/sslmode
  logic into `config/settings.py` itself, guarded to skip SQLite. Re-verified: 257/257 both DB backends.
- **The CI/CD pipeline's first-ever real GitHub Actions run failed** — SSH could never reach the instance
  from GitHub's hosted runners (security group allows only the operator's own `/32`; GitHub's IP range is
  5,645 CIDRs, too large for a security group). **Fixed** with a self-hosted runner installed directly on
  the EC2 instance, with a documented security invariant (never reachable from `ci.yml` or any fork-PR
  workflow, since this repo is public). A second real bug (a stale password sanity check that never
  accounted for RDS) was caught by the same first run and fixed. **Third run: fully green end-to-end**
  — the strongest evidence in this pass, since the pipeline was actually exercised, not just reviewed.
- **Confirmed still-open, deliberately not touched**: the `IsAuthenticated | IsPropertyManager` no-op-OR
  permission gap (`docs/BUG_QUEUE.md`) — any authenticated user can create occupants and record payments.
  Flagged as the top blocker; left for a product decision rather than a unilateral fix, per this pass's
  explicit scope.
- **CloudWatch alarm investigated**: `karosl-staging-backup-failed` was in `ALARM` — root cause was a
  deliberate test (uploading to a fake bucket to prove the alarm fires), not a real failure; real backups
  succeeded before and after. Working as designed, self-clears on its next 24h evaluation.
- **Real gap found, not yet closed**: the SNS alarm-email subscription is `PendingConfirmation` — no alarm
  currently notifies anyone. Needs the account owner to click a confirmation email; cannot be done by an
  agent.
- **Full live smoke test performed**: login → dashboard → property → section → unit → occupant →
  occupancy → payment → receipt → audit trail → logout, all through the real UI with labeled test data
  created and cleaned up (`AUDIT-TEST DELETE-ME`), every write confirmed via the Audit Log. One cosmetic
  bug found (a duplicated success toast on payment recording) — confirmed **not** a duplicate write.

## RDS migration: PostgreSQL moved from the EC2 container to Amazon RDS (2026-08-19)

Same day's seventh pass, and the one `docs/AWS_DEPLOYMENT_PLAN.md` has called "Phase 3" since the plan was
written — deferred until "the data's value justifies the cost." With real tenant/payment data live since
this morning's Live Pilot audit, that trigger was pulled. Full record: `docs/RDS_MIGRATION.md`.

- **New RDS instance `karosl-staging-postgres`**: PostgreSQL 16.14 (exact match to the container's
  version), `db.t4g.micro`, Single-AZ, 20 GiB gp3 (autoscaling to 30), publicly inaccessible, storage
  encrypted, deletion protection on. New security group `karosl-rds-sg` allows inbound 5432 **only** from
  the EC2 app's own security group — no `0.0.0.0/0` anywhere.
- **Data migration verified row-for-row before cutover**: `scripts/migrate-to-rds.sh` (new) dumped the live
  container database, restored it into RDS over the network, and diffed row counts for all 9 record types
  (properties, sections, units, occupants, occupancies, payments, receipts, audit logs, users) — identical
  on both sides. Did not accept exit code 0 alone as proof.
- **A real bug found during the cutover itself**: the first attempt crash-looped the backend — Django kept
  connecting to the local `db` container instead of RDS, because `docker-compose.yml`'s base file hardcodes
  `DB_HOST`/`DB_PORT` in the backend's own `environment:` block, which beats `env_file`. Recovered in under
  a minute (restored the pre-cutover `.env`, restarted backend — the container database was never touched).
  Fixed at the root with a new `docker-compose.rds.yml` overlay, applied by `deploy-staging.sh`/
  `rollback-staging.sh` only when `.env`'s `DB_HOST` genuinely points away from `db`.
- **The recurring S3 backup/restore scripts needed a real fix, not just new config**: both hardcoded
  dumping/restoring against the local `db` container, which — kept running as a deliberate rollback safety
  net — would have caused the nightly backup to silently keep saving frozen, pre-migration data forever.
  Both scripts are now `DB_HOST`-aware, and both were run for real against RDS after the fix: a live backup
  landed in S3, and a live restore into a disposable database on RDS itself matched the known-good row
  counts.
- **Old container/volume kept, not deleted**, as a rollback safety net for a validation window — see
  `docs/RDS_MIGRATION.md` for the recommended removal timing.
- **Budget raised from $5 to $30/month** before RDS was created — the account's shared budget was already
  breached ($9.37 actual against a $5 ceiling) and gave no real signal for this decision.

## Safe CI/CD pipeline: git push → tests → build → deploy → smoke test (2026-08-19)

Same day's sixth pass. `git push` to `cloud-deployment` now automatically tests, build-validates, and
deploys to the live pilot — reversing `ci.yml`'s original deliberate choice to stay read-only, now that
there's a safe, scoped way to hand a workflow real credentials (a forced-command-restricted deploy key, not
the operator's own admin key).

- **A real incident, caught during manual testing before any CI involvement**: the (pre-existing, not
  newly-introduced) `deploy-staging.sh` never applied the HTTPS/CloudWatch overlay files — running it
  exactly as documented dropped port 443 for several minutes on the live pilot. Caught by an external check,
  fixed immediately (`docker compose -f ... -f docker-compose.https.yml -f docker-compose.cloudwatch.yml up -d`
  restored it), and then fixed at the root: both `deploy-staging.sh` and the new `rollback-staging.sh` now
  detect and always include the correct overlay files for every `docker compose` call.
- **A second bug found while verifying the first fix**: the internal health check hit plain HTTP, which
  301-redirects to HTTPS under the overlay — and `curl -f` doesn't treat a 301 as failure, so the check was
  reporting success without ever reaching Django. Fixed by checking response content
  (`grep '"status":"ok"'`), matching the pattern `scripts/verify-staging.sh` already used correctly.
- **A third bug found while testing the new rollback script**: `rollback-staging.sh`'s dirty-working-tree
  guard checked `git status --porcelain`, which flags untracked files (harmless scratch clutter) the same as
  real uncommitted changes — even though `git checkout` never touches untracked files. Fixed to check
  tracked-file modifications specifically (`git diff --quiet` / `git diff --cached --quiet`).
- **The port-443 incident recurred a second time** while testing "roll forward" after a rollback: checking
  out `cloud-deployment` and re-running `deploy-staging.sh` restored the still-unfixed, already-committed
  version of the script, because the first fix existed only as an uncommitted local patch at that point.
  Same immediate restoration, same root-cause fix already in place — but this recurrence is the concrete
  reason today's CI/CD work is committed and pushed promptly rather than left as local changes. Full log:
  `docs/CI_CD.md` §14.
- **New `scripts/rollback-staging.sh`**: reads `~/.karosl-deploy-history` (written by every successful
  `deploy-staging.sh` run) for the previous known-good commit, checks it out, rebuilds, restarts, verifies —
  never touches the database, and explicitly does not attempt automated migration downgrades (a real,
  documented limitation of code-only rollback, not silently papered over).
- **Dedicated, restricted deploy key**: generated separately from the operator's admin key, installed with a
  `command=` forced-command restriction on the instance so it can only ever run
  `scripts/ci-deploy-entrypoint.sh` — a leaked key's blast radius is "trigger a deploy," not "arbitrary
  shell." Private half went straight from a scratch file into `gh secret set`, never printed.
  `gh secret list` confirms exactly `EC2_HOST`/`EC2_USER`/`EC2_DEPLOY_KEY` — nothing extra.
- **Two workflows, not one**: `ci.yml` stays read-only (`dev` + PRs); new `deploy-staging.yml` owns
  `cloud-deployment` exclusively — tests and build must all pass (`needs:`) before the deploy job can start,
  and a feature branch is never auto-deployed.
- Full reference: `docs/CI_CD.md`.

## Basic CloudWatch observability (2026-08-19)

Same day's fifth pass. CloudWatch monitoring genuinely didn't exist before this — confirmed directly
(`describe-log-groups`/`describe-alarms`/`list-topics`/`list-dashboards` all empty beforehand), unlike the
last three tasks today which were mostly audits of things already built.

- **3 log groups** (`/karosl/staging/{django,nginx,backup}`, 14-day retention): Django's WARNING+ file log
  and the backup script's `[EVENT]` output ship via a newly-installed CloudWatch Agent (file tailing —
  confirmed the dnf-installable agent version, 1.300067.1, predates native journald support, so file tailing
  was the right call, not journald); nginx ships via Docker's built-in `awslogs` logging driver.
- **A real correctness bug caught and fixed before it shipped**: wrapping the backup service's `ExecStart`
  in `tee` to get a stable file path would have silently broken failure detection — a bare
  `cmd | tee -a file` pipeline reports `tee`'s exit status (always 0), not the backup script's. Fixed with
  `set -o pipefail`; verified `systemctl is-failed` still correctly reports `failed` on a forced test failure.
- **Backup monitoring wired up for real** (the "future work" `docs/S3_BACKUP_ARCHITECTURE.md` §11 described
  earlier today): metric filters turn `[EVENT] BACKUP_FAILED`/`UPLOAD_FAILED`/`BACKUP_SUCCEEDED` into
  CloudWatch metrics. Verified end to end with a real forced failure (nonexistent S3 bucket, run through the
  actual systemd path): the metric incremented within about a minute.
- **4 alarms** (EC2 status check, sustained high CPU, low disk, backup failure) → 1 SNS topic → your email
  (subscription pending your confirmation — check your inbox). **A second real gotcha caught while testing,
  not left for later**: the CloudWatch Agent auto-tags `disk_used_percent`/`mem_used_percent` with
  `path`/`device`/`fstype`/`host` dimensions; the first version of the disk alarm queried the metric without
  them and sat in a false `ALARM` (missing-data breach) despite real usage being 57%. Fixed by matching the
  actual published dimensions; confirmed transitioning to `OK` against real data afterward.
- SNS-publish path verified via `set-alarm-state` (forced `ALARM` → confirmed action fired via alarm history
  → reset to `OK`); real email delivery still needs your subscription confirmation.
- One dashboard, `KarosL-Staging`. Full reference: `docs/CLOUDWATCH_MONITORING.md`.

## S3 backup: explicit encryption check + monitoring-event structure (2026-08-19)

Same day's fourth pass, closing two specific gaps found by comparing the S3 backup work below against a
fuller brief: `backup-to-s3.sh` now checks the uploaded object's actual `ServerSideEncryption` field (not
just the bucket's default-encryption policy) and prints `encrypted: AES256` on success; both
`backup-to-s3.sh` and `restore-from-s3.sh` now emit `[EVENT] BACKUP_STARTED/SUCCEEDED/FAILED`,
`UPLOAD_FAILED`, and `RESTORE_TEST_SUCCEEDED/FAILED` markers — verified on both the success path and a
deliberately-broken failure path (a nonexistent bucket correctly produced `UPLOAD_FAILED`, not a silent
partial success). No CloudWatch resources created — this only prepares the log structure a future setup
would consume. Full reference: `docs/S3_BACKUP_ARCHITECTURE.md` §§11–12.

## S3 backup restructure + restore automation (2026-08-19)

Same day's third pass, after the HTTPS-via-IP work below. The S3 backup mechanism it verified already existed and
worked; this pass closed the two real gaps found while reviewing it against a fuller backup-architecture
brief: **no restore automation existed**, and the object layout didn't separate database backups from any
future application-upload path.

- **New `scripts/restore-from-s3.sh`.** Automates the disposable-database restore procedure already
  documented in `docs/DEVOPS.md` §12. It cannot reach the live database under any flag — it hard-refuses if
  `--target-db` matches the live `POSTGRES_DB` (read from the container's own environment) or `postgres`.
  Verified for real: a fresh backup was taken, restored via the script, row counts (3 properties / 4
  sections / 12 units / 17 occupants / 15 occupancies / 14 payments / 14 receipts) matched the live database
  exactly, the disposable database was confirmed dropped, and the live database's own counts were unchanged
  before and after.
- **Key layout restructured.** New backups now go to `database/karosl_db_<date>_<time>.sql.gz` (was
  `pg_dump/<year>/karosl-staging-<date>-<time>.sql.gz`). Old objects were left exactly where they are — nothing
  deleted or migrated.
- **Tiered retention added.** Daily backups still expire at 30 days; a new monthly tier
  (`database/monthly/<year>-<month>.sql.gz`, one S3-to-S3 copy per calendar month, no second `pg_dump`) is
  kept for 400 days.
- **IAM policy extended** to the new `database/*` prefix (read+write) while keeping `pg_dump/*` read-only
  for historical restores — still no `s3:*`, no `s3:DeleteObject`, no other buckets.
- Bucket security (versioning, SSE-S3, all four Public Access Block flags) re-confirmed unchanged after the
  lifecycle edit. Both `verify-staging.sh` targets stayed 12/12 throughout — the running application was
  never touched by any of this.
- Full reference: `docs/S3_BACKUP_ARCHITECTURE.md`.

## HTTPS via bare EC2 IP (2026-08-19)

Same day's second pass, after the Live Pilot audit below. `https://<EC2_PUBLIC_IP>` now shows a real,
browser-trusted certificate — Let's Encrypt IP-address certificates only went GA 2026-01-15, so this wasn't
achievable before. **The existing sslip.io-hostname HTTPS path was kept running unchanged, not replaced** —
two independent `server{}` blocks now share port 443, picked via `default_server` (bare-IP/no-SNI
connections) and SNI (hostname connections) respectively.

- **A real blocker, found and worked around, not assumed away.** The instance's dnf-packaged certbot
  (2.6.0) predates IP-cert support entirely. Installing a modern certbot (5.7.0) via `pip` initially still
  resolved to 4.2.0 — traced to AL2023's system Python being 3.9, one below certbot 5.x's `>=3.10`
  requirement. Installing the official `python3.12` package and rebuilding the venv against it fixed this.
  Renewal was cut over to the new binary via a systemd drop-in override, not by touching the dnf package's
  files (which a future `dnf update` could silently revert, or which owns the working timer units).
- **A pre-existing gap, found rather than caused.** `/etc/letsencrypt/renewal-hooks/deploy/reload-karosl-nginx.sh`
  already existed from 2026-07-31 and already reloads nginx after any cert's renewal — closes what would
  otherwise have been a real "nginx never picks up a renewed cert" problem for both certificates, not just
  the new one.
- **Renewal proven, not just configured.** `certbot renew --cert-name <IP> --force-renewal` was run for
  real rather than waiting for the ~6-day natural expiry: succeeded, the deploy-hook fired, and
  `verify-staging.sh` was green immediately after with zero manual restart.
- **Full browser smoke test against the bare-IP origin**, with a fresh login (cookies don't carry over
  between origins): login through Property Explorer, zero console errors (no mixed content, no CORS, no
  CSRF), `AUDIT-TEST`-prefixed records archived afterward, dashboard back at the exact pre-test baseline.
- **`scripts/recover-staging.sh` extended and tested for real** against the already-running instance so a
  *future* IP change repairs both certificates automatically, not just the hostname one — including a real
  bug caught and fixed during that test: the orphan-sweep regex needed to exclude the current IP as well as
  the current hostname, or it would have deleted the certificate it had just issued.
- Full reference: `docs/HTTPS_IP_CERTIFICATE.md`.

## Live Pilot phase entered (2026-08-19)

**Staging now holds real accommodation records and stays running continuously.** This was a hardening
audit, not a build — most of what "harden for real data" would ask for already existed from the 2026-08-01
sprint below (verified S3 backups, one-command recovery, HTTPS). The audit's job was to confirm those
mechanisms actually hold up under the live-pilot bar and to change the one thing that hadn't been decided
yet: **the instance no longer stops between sessions.**

- **Data persistence proven, not assumed.** Row counts (2 properties, 3 sections, 11 units, 16 occupants, 14
  occupancies, 13 payments, 13 receipts) matched exactly before and after a full `db`/`backend`/`frontend`
  container restart — confirms the data lives on the `postgres_data` named volume, not container-ephemeral
  storage.
- **Backup verified end to end, not just installed.** `backup-to-s3.sh --dry-run` then a real run both
  succeeded (21 tables, 21 data blocks). More importantly: `karosl-backup.timer` had not fired since
  2026-08-01 (the instance was off the whole time), and `Persistent=true` caught up correctly — it fired
  ~4 minutes after this boot without prompting, confirmed via `journalctl`, with `systemctl --failed`
  showing zero failed units. This is the exact scenario `Persistent=true` was added for, and it worked.
- **Smoke-tested live, in a browser, against the real HTTPS URL** — login, dashboard, create property →
  section → unit, register occupant, assign occupancy, record payment, generate receipt, Property Explorer.
  All worked. Test records were prefixed `AUDIT-TEST` and archived afterward (checked out → occupant
  archived → unit archived → section archived → property archived); the dashboard returned to the exact
  pre-test baseline (14/24 beds, 16 active occupants, UGX 4,620,000 outstanding). **The payment and its
  receipt (`RCP-2026-00014`) remain permanently** — KarosL has no delete path for financial records by
  design, so this is one real `AUDIT-TEST`-tagged payment now in staging's history, clearly labeled as such.
- **Two findings worth tracking, neither blocking:** (1) an occupant named "Verify Tester" from the
  2026-07-31 verification pass was never cleaned up and is baked into what this doc calls the "known-good
  baseline" — it's real leftover test data, just not from this pass, and not removed today since deleting
  someone else's data wasn't this audit's call to make unilaterally. (2) The Administration → Units filter:
  selecting a property with "All Sections" does not actually filter the units table by property (it lists
  every property's units regardless); selecting a specific section filters correctly. Minor, cosmetic, not
  data-affecting.
- **AWS footprint unchanged and clean:** no RDS, NAT Gateway, ALB, or extra EBS/EIP for KarosL. The only
  RDS instance and idle Elastic IP on the account (`dc-intern-postgres`, `16.192.137.239`) belong to an
  unrelated project sharing the account/budget — not KarosL's to fix, flagged for awareness only.
- **Logs clean.** No repeated DB-connection errors, no unhandled exceptions since today's restart. The only
  `ERROR`-level entries found were historical `DisallowedHost` errors from past IP churn (self-resolving,
  already understood) and routine internet background-noise scans (`/api/.env`, `/api/graphql`, etc.), all
  correctly answered with 404/401 — no data exposed.

**What changes now that this is continuous, not intermittent:** the Elastic-IP/domain gap (below) goes
dormant while the instance stays up — no more IP churn if it is never restarted — but stays exactly as
urgent as before for the day it *is* restarted (a dependency bump, an instance-type change, an AWS
maintenance event). Do not treat "it hasn't broken since going live" as "it's fixed." The purchased domain
is still the real fix, still pending client budget sign-off.

## Staging stopped, with one-command recovery (2026-08-01)

**Staging is STOPPED** (compute billing off) after the demo-readiness work, and restarting it is now a
single command instead of four manual steps across two machines.

```bash
./scripts/recover-staging.sh     # stopped -> running -> verified working
./scripts/verify-staging.sh      # "is staging actually up?" — read-only, any time
```

Both run from the **workstation**. `recover-staging.sh` starts the instance (retrying AWS capacity errors),
repairs the `.env` origins, issues a certificate for the new hostname only if one is missing, recreates the
containers, deletes orphaned certificates, and verifies from outside. **Proven end to end**, not just
written: the instance was stopped, `verify-staging.sh` correctly reported it down, `recover-staging.sh`
brought it back unattended to **12/12 checks passing**, and a second run correctly skipped certificate
issuance and found no orphans.

**The failure this addresses is deceptive, which is why it kept costing time.** After a restart the
containers come back automatically with the **old hostname still in their stored environment**
(`STAGING_DOMAIN` on the frontend, `ALLOWED_HOSTS` on the backend). Their healthchecks hit `localhost`, so
all three report **healthy**, and nginx serves the SPA with a **200** — while presenting a certificate for a
hostname that no longer resolves there and Django returns **400 to every API call**. `docker compose ps`
cannot see this. Only an external check over the real hostname can.

**Ordering trap now encoded in the script:** the old certificate must outlive the old containers. nginx
refuses to start when `ssl_certificate` points at a missing file, so deleting the orphan *before*
recreating the containers would leave the frontend unable to boot.

### Known-good baseline — what a healthy staging looks like

Confirmed **unchanged across a full stop → start → recover cycle**, so this is what recovery should restore:

| | |
|---|---|
| Data | 2 properties, 3 sections, 11 units, 16 occupants, 14 active occupancies, 13 payments, 13 receipts |
| Migrations | 40 applied, none pending |
| Users | `karosadmin` only |
| Containers | 3/3 `Up (healthy)` |
| Certificates | exactly **1** (orphans are a bug, not a leftover) |
| Timers | `karosl-backup.timer` and `certbot-renew.timer` both active after boot |
| External checks | 12/12 in `verify-staging.sh` |

A final `pg_dump` was pushed to S3 before stopping, so this dataset survives the instance entirely.

**Standing cost, unchanged:** the address moved twice more during this work (`16.171.114.188` →
`16.171.227.174` → `13.61.179.252`). Recovery is now cheap, but it is a *treatment*. Only an Elastic IP or a
purchased domain removes the cause.

## Demo readiness: Reports built, demo data seeded (2026-08-01)

**Reports is no longer a placeholder.** The three cards that had said "Coming Soon" since the feature was
deferred from v1.0 on 2026-07-04 now produce real reports, each viewable in the page and downloadable as
CSV or XLSX. This closes the longest-standing known gap in `docs/PROJECT_STATE.md`.

**New `backend/apps/reports/`** — three read-only endpoints, **no new models and no new business rules**:

| Endpoint | Shows |
|---|---|
| `/api/reports/occupancy/` | Capacity, occupied, available and occupancy rate per property, plus totals |
| `/api/reports/financial/` | Collections, outstanding balances, per-property split, payment-method breakdown, optional date range |
| `/api/reports/occupants/` | Every active occupant with unit assignment, contact details and balance |

Occupancy reuses the capacity maths from `DashboardSummaryView`; balances go through
`PaymentService._calculate_occupancy_charge`. **A report therefore cannot disagree with what an occupant's
own profile shows** — which is the whole reason for reusing rather than reimplementing.

**Two design decisions worth knowing:**

- **The financial date range filters payments only.** What someone owes today is not a function of which
  dates you are looking at, so narrowing the window changes collections without pretending the debt moved.
- **Payments from occupants with no active unit are attributed to "Unassigned", not dropped.** That is a
  real case (BUG-022), and dropping them would make the per-property totals silently disagree with the
  headline figure. A test asserts they reconcile.

**Guarded against the BUG-011 failure mode.** `ExportService` maps a header to a row key with a lossy
`header.lower().replace(" ", "_")`; a mismatch yields a column that exists but is **always blank**, which is
exactly how three of the four original exports shipped. Headers are now declared beside their keys, and
three tests check the transform, the keys the reports actually produce, and that no exported column is
blank in every row.

**New `manage.py seed_demo_data`** — the repo's first management command. Creates a realistic hostel
(2 properties, 3 sections, 11 units, 16 occupants, 13 payments) with **deliberately uneven occupancy**, so
the Property Explorer's traffic-light visualisation exercises full, partial and vacant states rather than
showing one flat colour. It goes through the **service layer** rather than writing rows directly, so
everything obeys the real validation and receipt-generation rules — a demo dataset that could not have been
produced through the UI would be worse than none. It refuses to run when business data exists unless
`--reset` is passed, and `--reset` never touches users or the audit log.

**Test baseline: backend 257/257** (237 + 20 new), **frontend 52/52** (45 + 7 new), build clean, lint
still exit 0 with one fewer warning. Green in CI on **both SQLite and PostgreSQL**.

Also fixed on the Reports page while it was being rewritten: an unused `Card` import (one of the known lint
warnings) and a `window.location.href` navigation that forced a full page reload inside the SPA.

## Continuous integration (2026-08-01)

**KarosL's test suites now run automatically.** `.github/workflows/ci.yml` runs on pushes to `dev` and
`cloud-deployment` and on every pull request. Until now there was no `.github/` directory at all: the
237-backend / 45-frontend baselines quoted throughout this document were produced by someone running the
suites by hand and typing the numbers in. They are now machine-enforced.

**Three parallel jobs, ~2m20s total wall time** (first run, before layer caching):

| Job | Result | Time |
|---|---|---|
| Backend tests (sqlite) | **237/237** | 2m09s |
| Backend tests (postgres) | **237/237** | 2m06s |
| Frontend lint, test, build | **45/45**, build clean | 32s |
| Docker images build | both images built | 55s |

**The backend runs a SQLite/PostgreSQL matrix**, not SQLite alone. PostgreSQL is what Docker and AWS
staging actually run, and this codebase has already had bugs that exist only at the database level
(BUG-007 and BUG-010, on the occupancy end-date CHECK constraint). Verified that the two legs are genuinely
different rather than silently both SQLite: the logs show `test_karosl_ci` created on PostgreSQL versus
`file:memorydb_default?mode=memory&cache=shared` on SQLite.

**CI was verified by making it fail, not only by making it pass.** A throwaway branch broke one backend
assertion and one frontend assertion and opened a pull request. Both backend legs and the frontend job went
**red**, traced in the logs to exactly those two breaks — and the Docker job correctly stayed **green**,
because the images still build. That also confirmed the `pull_request` trigger works, which the push
trigger alone would not have exercised. The branch and PR were deleted afterwards.

**Deliberately not included:** no deploy step, no registry push, and **no AWS credentials in the repo** —
it is public, so anything a workflow can reach is effectively public. Deployment stays the manual path in
`docs/AWS_EC2_DEPLOYMENT.md`. Branch protection (requiring CI to pass before merge) is a GitHub repo
setting, not a file, and is left for a deliberate decision.

**Note for the next person:** the repo's default branch is **`dev`**, not `main` or `master` — worth
knowing before opening a PR.

## Automated backups to S3 (2026-08-01)

**Staging database backups are now automated, verified, and off the instance.** This closes the gap that
both `docs/RELEASE_PLAN.md` and `docs/DOMAIN_HTTPS_PLAN.md` §12 independently rated the top remaining
risk: HTTPS had made the app usable with real data while `pg_dump` was still a manual habit, and the only
copy of that data lived on the same EBS volume as the compute.

**What was built:** `scripts/backup-to-s3.sh` (dump → verify → gzip → upload → prune) plus
`deploy/systemd/karosl-backup.{service,timer}`, running nightly at 02:30 UTC with `Persistent=true` so a
run missed while the instance is stopped fires on the next boot rather than being skipped. One private,
versioned, SSE-S3-encrypted bucket in `eu-north-1` with a 30-day lifecycle expiry and noncurrent-version
purge. **No new inbound port, no RDS, no NAT, no load balancer, no Elastic IP.**

**`pg_dump` was chosen over refactoring `BackupService`** because it is the only *complete* backup:
KarosL's own `BackupService` covers 8 business models and deliberately excludes users, auth tokens,
`AuditLog`, and `Backup` rows. The restore drill confirmed the dump carries all of them.

**Security posture — verified by trying the operations, not by reading the policy:** access is an EC2
instance role (`karosl-staging-backup-role`); `aws sts get-caller-identity` on the box returns the role
ARN and `~/.aws/credentials` does not exist. The role can write and read the `pg_dump/` prefix but
**`s3:DeleteObject` returns `AccessDenied`**, so a compromised instance cannot erase backup history, and
`ListBucket` outside that prefix is denied too. Expiry is the bucket lifecycle's job, not the instance's.

**Restore drill: 21/21 tables match.** A dump was pulled back *from S3* (not the local copy), restored
into a disposable `karosl_restore_test` database, and every table's row count compared against live —
identical, zero errors, live database untouched.

**Staging was found broken again on arrival, exactly as predicted.** The instance had been stopped since
2026-07-31, so its IP had moved `51.20.144.52` → `16.171.114.188`; the API returned `400` while the SPA
returned `200`, hiding the outage. Repaired with the new `scripts/fix-staging-origins.sh`, which reads the
current IP from IMDSv2, rewrites the four origin variables, and **prints rather than runs** the certbot
commands (Let's Encrypt rate-limits against the shared `sslip.io` domain). New certificate issued for
`16-171-114-188.sslip.io`, expiring 2026-10-30. **HTTPS verification re-passed:** HTTP 301s to HTTPS,
`/api/health/` returns `{"status":"ok","database":"ok"}` over a trusted certificate (`Verify return code:
0`), deep links load, protected routes 401, HSTS present, 3/3 containers healthy, `check --deploy` reports
**0 issues**, no pending migrations, and 8000/5432/5173 confirmed still closed.

**New finding — stale certificates accumulate.** Every IP change leaves the previous hostname's
certificate behind, and it can never renew again because that address no longer routes to this instance.
`certbot-renew.timer` will therefore start logging failures, and they will pile up one per restart. The
stale `51-20-144-52.sslip.io` certificate was deleted this pass; one certificate now remains. Folding that
cleanup into `fix-staging-origins.sh` is the obvious follow-up so it travels with the repair.

**Not done this pass:** the leftover 2026-07-29 smoke-test data (`KG1`/`SMK1`, 5 students, 2 payments) is
**still on staging** — the deletion was blocked by a tooling guard, not by any product problem. A ready-to-run
script is staged on the instance at `~/purge-smoketest-data.py`; run it with
`docker compose exec -T backend python manage.py shell < ~/purge-smoketest-data.py`. It deletes business
data only and preserves the audit log. A verified backup was taken immediately beforehand.

## Domain + HTTPS on AWS staging (2026-07-31)

**KarosL staging now serves HTTPS at a domain**, with a browser-trusted Let's Encrypt certificate, an HTTP→HTTPS
redirect, and automated renewal. This closes the limitation that had blocked real use — the login POST is no
longer plaintext.

**Domain:** `51-20-144-52.sslip.io` — a free wildcard-DNS hostname derived from the public IP. No registrar, no
DNS account, no cost, and a real certificate. **No Elastic IP was allocated**, and no RDS, NAT Gateway, load
balancer, ECS/Fargate, or CloudFront was created. Exactly one new inbound port: **443**
(`sgr-0b29986c961ba61aa`).

**Two problems were found before any change was made.** First, **staging was broken**: the instance had restarted
that morning and its public IP moved `13.62.49.29` → `51.20.144.52`, but the server `.env` still pinned the old
address, so every API call returned `400 DisallowedHost`. The SPA still loaded — nginx serves static files
regardless — so the outage was invisible from the home page. Second, **`SECURE_PROXY_SSL_HEADER` was absent from
the active settings module**; it exists only in `backend/config/settings_production.py`, which nothing imports.
Enabling `SECURE_SSL_REDIRECT` behind TLS-terminating nginx without it would have produced an infinite redirect
loop and taken the whole app down.

**Design:** TLS terminates at the **existing frontend nginx** — not at a load balancer, which keeps the no-ALB
guardrail intact. Certificates are obtained by certbot on the host in `--webroot` mode (the container owns port
80, so `--standalone` cannot work) and bind-mounted read-only. The nginx config is **mounted, not baked**, with
the domain injected via the image's `envsubst` templating, so **enabling HTTPS required no frontend image rebuild**
— avoiding the known `t3.micro` OOM risk — and **the real hostname is in no committed file**.

**Verified (15/15):** HTTP 301s to HTTPS; SPA and deep-link refresh load over HTTPS; `/api/health/` returns
`{"status":"ok","database":"ok"}`; certificate valid (`Verify return code: 0`, issuer Let's Encrypt, expires
2026-10-29); login returns a proper DRF validation error rather than a CSRF/CORS/gateway failure; protected routes
401; HSTS present; all three containers `Up (healthy)`; **`manage.py check --deploy` reports 0 issues**, down from
the four TLS warnings; `certbot renew --dry-run` succeeds with the timer enabled; ports 8000/5432/5173 confirmed
still closed from the internet, 80 and 443 open.

**Two healthcheck traps were found and handled**, either of which would have marked a working container unhealthy
or — worse — falsely healthy: the frontend's `wget http://127.0.0.1/healthz` must not be redirected to HTTPS
(certificate verification against a loopback address fails), and the backend's `curl` to Gunicorn bypasses nginx,
so Django would answer 301 — which `curl -f` treats as success, leaving a healthcheck that no longer tests the
database. Fixed with a port-80 `/healthz` location and `SECURE_REDIRECT_EXEMPT`.

**Authenticated business workflow re-verified over HTTPS (12/12):** login → dashboard → create property → section
→ unit → register occupant → assign occupancy → record payment (receipt `RCP-2026-00003` auto-generated) →
**valid 1-page PDF receipt** → Property Explorer hierarchy → logout → token rejected on reuse. Run with a
temporary superuser that was deleted afterwards along with every record it created; only `karosadmin` remains.

**Note:** the staging database still holds properties `KG1`/`SMK1`, 5 students, and 2 payments left over from the
2026-07-29 smoke test — unrelated to this sprint, left untouched, worth clearing before any demo.

**Standing cost of no Elastic IP:** the public IP — and therefore the sslip.io hostname and its certificate —
changes on every stop/start. Runbook: `docs/DOMAIN_HTTPS_PLAN.md` §9. A purchased domain is recommended before
real users.

**Cost correction:** an Elastic IP attached to a *running* instance costs the **same** as the auto-assigned public
IPv4, not extra. It bills only when the instance is stopped — which is exactly this project's usage pattern, and
is why no EIP was allocated. `dc-intern-backend` remains a live example of that trap.

## Post-deployment verification & hardening pass (2026-07-29)

A verification and hardening pass was run against the live staging deployment. **No business features added, no UI changes, no application code changed, no new AWS resources created.**

### Smoke test — 14/14 workflows pass

Exercised against the live public IP as real authenticated HTTP calls: frontend load, login, session persistence, dashboard, create property → section → unit, register occupant, assign occupancy, record payment, receipt JSON + **valid PDF**, Property Explorer hierarchy with live occupancy counts, logout with immediate token invalidation, and 401 on six protected routes unauthenticated. The **over-capacity guard** was also confirmed still enforced (a third assignment to a capacity-2 unit was rejected).

One apparent failure was traced to the **test harness, not the product**: `UID` is readonly in bash, so a captured unit id was silently replaced by the shell's own uid. Documented in `docs/DEVOPS.md` §10 so it doesn't cost anyone an hour again.

### Container health — clean

All three services `Up (healthy)` with `restart: unless-stopped` and **0 restarts** since launch. 40 migrations applied, `migrate --check` clean. **0 backend tracebacks/ERRORs, 0 PostgreSQL FATALs, 0 nginx 5xx.** Django admin static assets (200), SPA bundle (200), and nginx `/healthz` (200) all serving.

### Security review — all checks pass

`DEBUG=False`; `SECRET_KEY` 50 chars, not the insecure placeholder, present only in the server's `.env` (mode `600`, gitignored, 0 uncommitted files in the repo); `ALLOWED_HOSTS`, `CSRF_TRUSTED_ORIGINS`, and `CORS_ALLOWED_ORIGINS` all correctly scoped to the EC2 IP with `CORS_ALLOW_ALL_ORIGINS=False`. Host listening sockets are **only** `:80` (public), `:22` (SG-restricted to the admin `/32`), and `:8000` **bound to `127.0.0.1` only** — PostgreSQL is not published to the host at all. Externally confirmed: ports **8000, 5432, 5173, and 443 are all closed**; only 80 is open. **No `demo` account exists** on staging; the only account is `karosadmin`.

`manage.py check --deploy` reports 4 warnings, all four being TLS-related (`SECURE_HSTS_SECONDS`, `SECURE_SSL_REDIRECT`, `SESSION_COOKIE_SECURE`, `CSRF_COOKIE_SECURE`) — the expected and documented consequence of HTTP-only staging, resolved by the HTTPS sprint. Notably **absent** are `W018` (DEBUG on) and `W009` (weak SECRET_KEY), which is positive evidence rather than silence.

### Known limitations (staging, accepted)

- **No HTTPS.** Traffic is plaintext HTTP, including the login POST. Acceptable only because staging holds no real data — and the reason no real tenant data may be entered.
- **No automated backups.** `pg_dump` is manual; the `postgres_data` volume survives reboots and `docker compose down`, but not `down -v` or instance termination.
- **Single point of failure.** One instance, one container database, no replication.
- **Public IP is ephemeral** (no Elastic IP) — it changes on stop/start and requires a `.env` origin update each time.
- KarosL's own `BackupService` does **not** cover users, auth tokens, `AuditLog`, or `Backup` rows; only `pg_dump` is a complete backup.

## AWS staging DEPLOYED (2026-07-29)

**KarosL is live on AWS staging.** Region `eu-north-1`, instance `i-0afd1871b46296500` (`karosl-staging-ec2`, `t3.micro`, Amazon Linux 2023), security group `karosl-staging-sg` (`sg-065fb018e22aa18a5`), 10 GB encrypted gp3 root volume, auto-assigned public IP. The stack is the unmodified `docker-compose.yml` — nginx/React + Gunicorn/Django + PostgreSQL container — deployed from the new `cloud-deployment` branch into `/home/ec2-user/apps/karosl`.

**Deliberately not created:** RDS, NAT Gateway, load balancer, ECS/Fargate, Elastic IP, extra EBS volumes.

**Verified live:** all three containers healthy; 40 migrations applied against PostgreSQL; `/api/health/` returns `{"status":"ok","database":"ok"}` *through the public IP*, proving the whole internet → security group → nginx → Gunicorn → PostgreSQL chain; SPA loads with deep-link refresh working; `/api/auth/login/` returns a proper Django validation error rather than a gateway error; protected endpoints return 401; ports 8000 and 5432 confirmed unreachable from the internet.

**Authenticated access verified:** `karosadmin` password set; login through the public IP returns a DRF token and authenticated reads of dashboard/properties/occupants all return 200.

**Outstanding:** the business-workflow walkthrough (create property → register occupant → record payment → receipt) has not been run on staging; the database is empty apart from the admin user.

**Two environment realities found by deploying for real:**
- Amazon Linux 2023 ships Docker with **buildx 0.12.1**, but Compose v5 requires **≥ 0.17.0**, so `docker compose build` fails outright until a current buildx plugin is installed. `scripts/server-setup.sh` now handles this.
- A `t3.micro` has ~916 MB usable RAM. A 2 GB swapfile was added before building; the previously-documented OOM risk for the frontend `npm run build` is real, not theoretical.

**Cost posture:** no Elastic IP, so a stopped instance bills only its 10 GB EBS volume. Stop it between sessions; note the public IP changes on restart and the `.env` origins must be updated.

---

Snapshot as of 2026-07-29, after the AWS **staging preparation** pass (see `docs/AWS_STAGING_CHECKLIST.md` and `docs/AWS_EC2_DEPLOYMENT.md`). Prior snapshot (2026-07-23) was the AWS deployment planning pass (`docs/AWS_DEPLOYMENT_PLAN.md`); before that (2026-07-04), the Cloud Engineering Phase's containerization pass (`docs/DEVOPS.md`, `docs/DEPLOYMENT.md`), which itself followed the RC Final Stabilization Closeout (`docs/RELEASE_PLAN.md`, `docs/BUG_QUEUE.md`).

## AWS staging preparation (2026-07-29)

**Documentation and deployment assets only. No AWS resources created, nothing deployed, no application code or business features changed.** KarosL has passed local Docker production simulation, so this pass prepared everything needed to execute Phase 2 of `docs/AWS_DEPLOYMENT_PLAN.md` — a single EC2 instance running the same Compose stack over HTTP, with PostgreSQL still in a container.

Delivered: `docs/AWS_STAGING_CHECKLIST.md` (account-safety gate, EC2 plan, security-group rules with the rationale for never exposing 5432, server setup, verification, cleanup), `docs/AWS_EC2_DEPLOYMENT.md` (the full command runbook plus a troubleshooting section), a mandatory cost-safety pre-deployment step in `docs/AWS_DEPLOYMENT_PLAN.md` and `docs/DEPLOYMENT.md`, staging env-var documentation in all three `.env.example` files, a troubleshooting section in `docs/DEVOPS.md` §10, and three optional helper scripts (`scripts/server-setup.sh`, `scripts/deploy-staging.sh`, `scripts/docker-logs.sh`).

**The gate is restated everywhere it matters: no AWS deployment proceeds before an AWS Budget with email alerts is configured and a test alert is confirmed received.**

Three configuration facts were established by reading the actual container definitions, and each one silently breaks a staging deployment if missed:
- `FRONTEND_PORT` defaults to `8080` and must be `80` on EC2 — the security group only opens port 80, so the app would otherwise be unreachable.
- `ALLOWED_HOSTS` must gain the EC2 public IP **and keep `localhost`** — the backend container's Docker `HEALTHCHECK` curls `http://localhost:8000/api/health/`, and Django returns 400 for an unlisted `Host`, marking the container permanently unhealthy while the app itself works fine.
- `VITE_API_BASE_URL` must stay `/api` — it is inlined into the JS bundle at build time, so an absolute URL would freeze the EC2 IP into the image and turn same-origin API calls into cross-origin ones.

Also confirmed while reviewing settings for the env documentation: KarosL uses **DRF Token authentication, not JWT** (`backend/config/settings.py`), so there is no separate JWT signing secret to manage — `SECRET_KEY` remains the only cryptographic secret.

## Where things stand

KarosL is a Django REST Framework + React (Vite) accommodation-management platform. Application stabilization (Release Candidate) is complete; the project is in the **Cloud Engineering Phase**, with AWS staging **deployed and live** in `eu-north-1` (see the top of this document). Core domain (properties → sections → units, occupants, occupancy, payments/receipts, administration, audit log, backup/export) is implemented and has been verified end-to-end against a live running instance, and verified running fully containerized (Docker Compose: Nginx + Gunicorn/Django + PostgreSQL) — see `docs/DEVOPS.md` for architecture and `docs/DEPLOYMENT.md` for build/run/verify steps.

## Docker stack re-verification (2026-07-23)

Ahead of the AWS EC2 deployment, the local production-like Docker stack was re-verified end-to-end on Docker Engine 29.1.3 / Compose v5.1.4. **No Docker files needed changes** — the 2026-07-04 containerization was audited and confirmed working as-is (zero gaps). All 11 verification points passed: both images build; all three services come up healthy; Django connects to PostgreSQL with 40 migrations applied and none pending; superuser creation works; the SPA loads through Nginx (including deep-link refresh via `try_files`); the frontend reaches the API through the Nginx `/api` proxy; token login works through the proxy; and a real write workflow (create property) was confirmed persisted by querying PostgreSQL directly. Backend tests are **237/237 in-container against PostgreSQL** and **237/237 native (SQLite)**; frontend `npm run build` is clean and `npm test` is **45/45** — so the non-Docker local workflow remains intact. See `docs/DEVOPS.md`/`docs/DEPLOYMENT.md` for architecture/commands and `docs/CHANGELOG.md` for the full verification record.

## AWS deployment planning (2026-07-23)

The AWS deployment architecture, cost controls, environment strategy, secrets handling, and exit path are now **documented ahead of provisioning any cloud resource** — see `docs/AWS_DEPLOYMENT_PLAN.md`. **Nothing has been deployed and no AWS resources have been created.** This was a documentation-only pass (no application code, no infra, no business features changed).

The plan is a cost-conscious, phased path that reuses the existing Docker Compose stack unchanged: **(1)** local Docker production simulation *(already done)* → **(2)** single small EC2 running Docker Compose (Postgres in a container; staging/demo) → **(3)** move DB to Amazon RDS PostgreSQL (env-vars-only swap) → **(4)** move backup files to S3 → **(5)** CloudWatch logging/monitoring → **(6)** optional future ALB + ECS/Fargate. A hard gate is documented: **no AWS resource may be created before an AWS Budget with email alerts is configured.** Next concrete step is Phase 2, gated on the "Before AWS" checklist (incl. budget alerts and removing/rotating the `demo` account).

## Containerization (2026-07-04)

KarosL now runs outside the developer's native machine setup, proven via a local, production-like Docker Compose stack:

- `backend/Dockerfile` — `python:3.12-slim`, Gunicorn (never `runserver`), migrations + `collectstatic` run automatically on container start via `backend/docker-entrypoint.sh`, WhiteNoise serving Django's own static assets.
- `frontend/Dockerfile` — multi-stage: `node:20-alpine` builds the Vite production bundle, `nginx:1.27-alpine` serves it and reverse-proxies `/api/`, `/admin/`, `/static/` to the backend.
- `docker-compose.yml` — production-like stack (Postgres + backend + frontend), all three healthchecked.
- `docker-compose.dev.yml` — optional containerized hot-reload dev loop (Django `runserver` + Vite dev server); the native venv/`npm run dev` workflow remains the primary path and is untouched.
- New `GET /api/health/` endpoint (`apps/core/views.py`) — unauthenticated liveness/readiness probe, checks DB connectivity, used by the backend container's `HEALTHCHECK`.

Two real, pre-existing gaps surfaced only by containerizing (both fixed, not previously visible because the native venv had extra packages/assumptions baked in by hand):
- `openpyxl` (used by `ExportService._write_xlsx`) was installed in the local venv but never listed in `requirements.txt` — the container's XLSX export tests failed until added.
- `SECURE_SSL_REDIRECT`/`CSRF_COOKIE_SECURE`/`SESSION_COOKIE_SECURE` were hardcoded to `not DEBUG`, silently assuming DEBUG=False implies HTTPS is present. The Docker Compose environment runs DEBUG=False with no TLS termination anywhere in the chain, so this forced HTTPS redirects and broke all HTTP access. Fixed by making these independently env-configurable (default behavior unchanged for real production behind TLS); `docker-compose.yml` explicitly sets them to `False` for this TLS-less local environment.

Verified end-to-end inside the container stack: `docker compose build` (both images), `docker compose up` (all three healthy), migrations applied against Postgres, full Django test suite (237/237) run inside the backend container, and a live login → create property → register occupant → dashboard summary chain through the frontend's nginx proxy, with data confirmed persisted in Postgres. Full detail in `docs/DEVOPS.md` and `docs/DEPLOYMENT.md`.

Full detail on what's local-only today vs. planned for S3 (backup JSON files only — everything else is either static app code or generated in-memory with no disk footprint) is in `docs/DEVOPS.md` §6.

## Prior state: Release Candidate Stabilization (complete)

## What works (verified live this pass)

- Authentication: login/logout, session persistence across refresh, protected routes, unauthorized-access redirects.
- Property / Section / Unit management, including status transitions (Active/Maintenance/Archived) and capacity/pricing.
- Property Explorer: live occupancy visualization, unit detail panel, quick actions.
- Occupant register/search/edit/profile/archive.
- Occupancy assignment (3-step wizard), over-capacity prevention, checkout, occupancy history preservation.
- Payments: full/partial/monthly billing, balance calculation, payment history, validation against non-positive amounts.
- Receipts: auto-generated per payment, searchable, PDF retrieval.
- Dashboard: live occupancy/outstanding/recent-payments figures, working quick actions.
- Administration: Properties, Sections, Units, Users tabs fully exercised; Pricing tab's underlying pricing engine confirmed correct via the payment/billing-mode tests (full click-through on the Pricing tab's own CRUD UI was not completed live due to test-script fragility, not a known product issue).
- Audit Trail: every action taken during this pass logged with correct actor/action/entity/timestamp.
- Backup & Export: backup creation, backup history, CSV export all confirmed working.
- Responsive layout: zero horizontal overflow across 6 key pages at desktop/tablet/mobile widths.

## Known gaps (not implemented, out of scope to add per "no new business features")

- ~~**Reports** page is a placeholder~~ — **closed 2026-08-01.** Deferred from v1.0 on 2026-07-04 as a product decision, and built when a client review made the "Coming Soon" cards a liability rather than an honest expectation-setter. All three reports now work and export to CSV/XLSX; see the demo-readiness entry at the top of this document.
- **Move occupant to another unit** is not implemented (no route, no service method). Present in `docs/WORKFLOWS.md`'s aspirational spec but never built.
- Archived properties are excluded entirely from the Property Explorer / Properties list API (`PropertyExplorerView` filters `is_active=True`) rather than shown with an Archived badge — a pre-existing, previously-documented design gap.
- No CI/CD pipeline, no S3/object storage integration, no TLS termination, and no cloud hosting yet — expected at this stage of the Cloud Engineering Phase, not regressions. Full detail and planned order of work in `docs/DEVOPS.md` §8–9.

## Fixed this pass (2026-07-04, RC Final Stabilization Closeout)

- Archived properties/sections could still receive new sections/units via Administration with no guard — now rejected server-side with a friendly error message. See `BUG_QUEUE.md`.
- `UnitTab`'s status badge rendered the raw lowercase enum instead of Title Case — cosmetic fix, no stored/API values changed. See `BUG_QUEUE.md`.
- `Backup Restore` dry-run executed against an isolated, disposable SQLite database (never the real dev database) with a realistic multi-entity dataset, including hard-deleted and corrupted records. All checks passed — **restore is confirmed production-safe** for the data it covers (Property, Section, Unit, PricingRule, Student, Occupancy, Payment, Receipt). Note: `AuditLog` and `Backup` records are intentionally outside restore's scope (by design), and restored rows' `updated_at` reflects the restore's own execution time, not the original backup timestamp (a pre-existing, cosmetic limitation of `BackupService.restore_backup`). Full detail in `BUG_QUEUE.md`.

## Fixed prior pass (2026-07-02, Release Candidate Verification Pass)

- Full-name search (occupants and payments) returning zero results — see BUG-026, BUG-027.
- Dashboard's own "Record Payment" quick action dead-ending through the unrelated Occupants list — see BUG-028.

## Test/build baseline (end of Cloud Engineering containerization pass, 2026-07-04)

- Backend: full Django test suite — **237/237 passing** (236 prior + 1 new health-check test), run both natively (SQLite) and inside the Docker container against PostgreSQL.
- Frontend: `npm run build` clean, `npm run lint` shows only pre-existing, unrelated warnings, `npm test` **45/45 passing** — verified natively; the Docker-built bundle was verified by loading it through the running frontend container instead of re-running the Vitest suite inside that image (Vitest/jsdom isn't part of the nginx runtime image by design).
- Docker: both images build clean; full stack (`db`, `backend`, `frontend`) starts healthy; login → create property → register occupant → dashboard summary verified end-to-end through the frontend's nginx proxy, with the write confirmed persisted in Postgres via `psql`.

## Test/build baseline (RC Final Stabilization Closeout, 2026-07-04 earlier)

- Backend: full Django test suite — **236/236 passing** (234 prior + 2 new tests for the archived-property validation guard).
- Frontend: `npm run build` clean, `npm run lint` shows only pre-existing, unrelated warnings, `npm test` **45/45 passing** (no frontend tests added — the cosmetic badge fix and backend-only validation guard needed no new frontend test coverage).

## Environment notes for whoever picks this up next

- Two onboarding overlays exist and stack: `WelcomeScreen` (dismissed via "Skip tour") automatically triggers `GuidedTour` immediately after, which needs its own dismissal (Escape key works, or click through its steps). Both use `localStorage` keys (`karos_welcome_dismissed`, `karos_tour_dismissed`) that persist once dismissed in a given browser profile.
- A `demo` / `demo12345` staff+superuser account exists in the dev database for manual testing (created in a prior session at the user's request, not deleted).
