# Feature tracker
Initial status NOT_STARTED for every feature. Allowed status: NOT_STARTED,
IN_PROGRESS, IMPLEMENTED, VERIFIED, BLOCKED. IMPLEMENTED is not VERIFIED.
VERIFIED requires executed relevant acceptance checks and evidence; mock tests
cannot verify live call/SMS or deployed acceptance. Live gates explicit M7.
Preserve dependency IDs; add change with ADR/owner scope approval.

| ID | Milestone | Layer | Depends on | Requirement IDs | Deliverable and acceptance | Status | Evidence |
|---|---|---|---|---|---|---|---|
| BE-00-01 | M0 | BE | - | NFR-08 | Initial API Python setup, health/config, lockfiles, local mock, test/lint; validated live fail-closed. | NOT_STARTED | — |
| BE-00-02 | M0 | BE | BE-00-01 | NFR-04,NFR-05 | Compose Postgres/Redis, Alembic baseline, worker skeleton/outbox test, clean migration/seed. | NOT_STARTED | — |
| BE-00-03 | M0 | BE | BE-00-01 | NFR-08 | Deterministic OpenAPI export, generated contract workflow and CI; drift test. | NOT_STARTED | — |
| FE-00-01 | M0 | FE | BE-00-03 | NFR-03,NFR-08 | Next.js/TS/Tailwind scaffold, typed transport, lint/build/test; accessible shell. | NOT_STARTED | — |
| BE-00-04 | M0 | BE | BE-00-02 | FR-19,NFR-07 | Config/secret policy, safe logs, budget/rate-limit primitives; no provider charges. | NOT_STARTED | — |
| BE-01-01 | M1 | BE | BE-00-02,BE-00-04 | FR-10,FR-11 | Organisations, sources, programmes, evidence/report schema; migration/constraints, seed trusted proof and isolated synthetic fixtures. | NOT_STARTED | — |
| BE-01-02 | M1 | BE | BE-01-01 | FR-05,FR-06 | Redaction/extraction DTO, scope and exact fingerprint/cache freshness tests. | NOT_STARTED | — |
| BE-01-03 | M1 | BE | BE-01-02 | FR-07,FR-08 | Search/reputation/safe-fetch adapter contracts and mock tests, SSRF/redirect/DNS negative cases; live integration pending approval. | NOT_STARTED | — |
| BE-01-04 | M1 | BE | BE-01-03 | FR-09,FR-12 | Grounded rule engine, report/evidence mapping and evaluator; definitive vs abstain, independent assessments. | NOT_STARTED | — |
| BE-02-01 | M2 | BE | BE-01-04 | FR-04,FR-13,FR-21 | Verification/case schema and private grants, scoped idem, 200 vs 202, no token/PII leak. | NOT_STARTED | — |
| BE-02-02 | M2 | BE | BE-02-01 | FR-12,NFR-05 | Durable queue/outbox and investigation runs; worker retries, generation lease, structured proposal awaiting review. | NOT_STARTED | — |
| FE-02-01 | M2 | FE | FE-00-01,BE-02-01 | FR-04,FR-09 | Web claim/message/URL form and report; accessibility, states, source dates and limitations. | NOT_STARTED | — |
| FE-02-02 | M2 | FE | FE-02-01,BE-02-01 | FR-13,FR-21 | Secure case access/track status, expiry, 202 pending, no cached private data. | NOT_STARTED | — |
| BE-03-01 | M3 | BE | BE-02-02 | FR-14,FR-19 | Staff auth/session/RBAC/CSRF, audit and login abuse tests. | NOT_STARTED | — |
| BE-03-02 | M3 | BE | BE-03-01,BE-02-02 | FR-15,FR-23 | Admin review workflow, expected version, approve/close/request-more, immutable audit and outbox; concurrent approval test. | NOT_STARTED | — |
| BE-03-03 | M3 | BE | BE-03-02,BE-01-01 | FR-11,FR-16,FR-18,FR-23 | Public sanitized projections, explicit publish/retire/correction/revalidate, search/filter, privacy test. | NOT_STARTED | — |
| FE-03-01 | M3 | FE | FE-02-02,BE-03-01,BE-03-02 | FR-14,FR-15 | Admin login/queue/review evidence, review actions and versions, RBAC/409 handling. | NOT_STARTED | — |
| FE-03-02 | M3 | FE | FE-03-01,BE-03-03 | FR-16,FR-23 | Source/registry management, public preview, correction/retire and audit UI. | NOT_STARTED | — |
| FE-03-03 | M3 | FE | FE-02-01,BE-03-03 | FR-18 | Public search/list/detail/filter/pagination/stale markers; no case IDs or private fields. | NOT_STARTED | — |
| BE-04-01 | M4 | BE | BE-03-02 | FR-17,FR-24 | Encrypted contact/consent, safe SMS outbox, adapter/callback/reconciliation, no duplicate or unauthorized message. | NOT_STARTED | — |
| FE-04-01 | M4 | FE | FE-02-02,BE-04-01 | FR-17,FR-24 | Optional consent/revoke, notification state and fallback; test no consent. | NOT_STARTED | — |
| BE-05-01 | M5 | BE | BE-02-01,BE-04-01 | FR-01,FR-02,FR-03,FR-22 | Single inbound voice adapter/session and tool orchestration; official SDK/signature tests, interrupts, actual engine. | NOT_STARTED | — |
| BE-05-02 | M5 | BE | BE-05-01 | FR-02,FR-03,FR-19 | Secure voice case handoff, consent, redaction, duplicate/hang-up, call budget and safe fallback; mocks only gate locally. | NOT_STARTED | — |
| FE-05-01 | M5 | FE | FE-02-01,BE-05-01 | FR-01,FR-22 | Configured hotline CTA, same backend results, accessibility, clearly distinguish demo availability. | NOT_STARTED | — |
| BE-06-01 | M6 | BE | BE-03-03,BE-04-01,BE-05-02 | FR-19,FR-20,NFR-04,NFR-07 | Telemetry/cost caps, retention and security regression, backup/restore plan, metrics API. | NOT_STARTED | — |
| FE-06-01 | M6 | FE | FE-03-02,FE-03-03,FE-04-01,FE-05-01,BE-06-01 | FR-20,NFR-03 | Admin analytics/audit/status, privacy page, cross-screen responsive and accessibility tests. | NOT_STARTED | — |
| QA-06-01 | M6 | QA | BE-06-01,FE-06-01 | FR-01–FR-24,NFR-01–NFR-08 | E2E full lifecycle, adverse/AI eval, migrations/contracts/CI, documented evidence and security gate. | NOT_STARTED | — |
| OPS-07-01 | M7 | OPS | QA-06-01 | NFR-04–NFR-08 | Owner-approved staging deploy, HTTPS, budgets/number/consent/terms, safe secrets and monitoring. | NOT_STARTED | — |
| OPS-07-02 | M7 | OPS | OPS-07-01 | FR-01,FR-07,FR-08,FR-17,FR-22 | Authorised actual inbound call/live evidence lookup and consented SMS; record real integration results, demo readiness. | NOT_STARTED | — |
