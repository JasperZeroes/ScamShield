# Deployment and operations plan — verify before use

## Environments
local: mock providers, synthetic seed, Postgres+Redis Compose, isolated web/API/
worker, no live calls/SMS. test CI: ephemeral DB/Redis, no provider secrets,
automated migration/contract/lint/typecheck/tests. demo staging: separate DB,
HTTPS, approved demo telephony number, restricted staff, guarded live voice/
research/SMS adapters and budgets, labelled demo data isolated. production:
not in scope until owner explicitly approves use, privacy and provider obligations,
number availability, monitoring and backup review.

## M0 decisions
Select deployment host and secure secret manager, runtime versions, regions
and costs; verify current official provider docs for phone number, voice/SMS
routing and verification; do not assume Nigerian number/short code availability.
Dedicated demo number can be non-Nigerian subject to availability and charges.
Validate official search and threat provider terms/quotas. GitHub repository
publishing and license require owner approval. No purchases/deploy automatically.

## CI / release
1. Clean checkout install from pinned lockfiles, test configuration validation.
2. Lint/format/typecheck, migrations on disposable PostgreSQL, deterministic
   OpenAPI export/client diff, unit/integration/E2E, Next production build.
3. Scan secrets/dependencies, review RBAC, safe fetch, redaction, state gates.
4. Build reproducible API/worker/web artifacts; use least-privilege identities.
5. Before deployment: HTTPS and same-origin routing, webhook signature origin,
   private DB/Redis, backups/restore, rate limits, environment live gates,
   budget/retry controls, real contact consent and notification configuration.
6. Owner-approved staging deploy; migrate with backup/rollback plan, seed only
   vetted records (demo fixture isolation), bootstrap admin securely.
7. Smoke: public home, verification, private tracker, search, admin review,
   voice provider, SMS delivery/pull fallback; verify app access for judging.
   Record verified URLs and redacted trace evidence (not secrets).
8. Rollback application version if incompatible; DB forward fix or tested
   reversible migration; never destructive rollback of live data without approval.

## Monitoring
Health liveness/readiness, dependency error counts, queue age/failed runs,
outbox delivery status, response latencies, call duration, escalation rates,
approval backlog, evidence insufficiency and expiry, public correction counts,
daily request/provider usage and cost. No user raw input/number. Alerts on
caps, suspicious traffic, failed SMS/review queue/DB. Runbook: disable affected
provider, keep cached current evidence only and clearly mark degradation;
open pending cases, do not fabricate verdicts. Pause SMS when uncertain.
Maintain demo access through confirmed judging period; verify current event
deadlines and credit expiry with organizer before planning final cutoffs.
