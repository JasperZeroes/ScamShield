# Backend build plan
Dependency-ordered vertical slices. Read matching PRD, TDD, DATABASE_CONTRACT,
API_CONTRACT, AI_AGENT_SPEC, SECURITY_PRIVACY and TEST_PLAN. Implement only
authorised features; add migrations/test/contract export for changed API.
Do not model every domain prematurely before its milestone; migrations evolve
with slices and reviewed cross-feature constraints. Gate evidence in tracker.

| ID | Milestone | Layer | Depends on | Requirement IDs | Deliverable and acceptance |
|---|---|---|---|---|---|
| BE-00-01 | M0 | BE | - | NFR-08 | Initial API Python setup, health/config, lockfiles, local mock, test/lint; validated live fail-closed. |
| BE-00-02 | M0 | BE | BE-00-01 | NFR-04,NFR-05 | Compose Postgres/Redis, Alembic baseline, worker skeleton/outbox test, clean migration/seed. |
| BE-00-03 | M0 | BE | BE-00-01 | NFR-08 | Deterministic OpenAPI export, generated contract workflow and CI; drift test. |
| BE-00-04 | M0 | BE | BE-00-02 | FR-19,NFR-07 | Config/secret policy, safe logs, budget/rate-limit primitives; no provider charges. |
| BE-01-01 | M1 | BE | BE-00-02,BE-00-04 | FR-10,FR-11 | Organisations, sources, programmes, evidence/report schema; migration/constraints, seed trusted proof and isolated synthetic fixtures. |
| BE-01-02 | M1 | BE | BE-01-01 | FR-05,FR-06 | Redaction/extraction DTO, scope and exact fingerprint/cache freshness tests. |
| BE-01-03 | M1 | BE | BE-01-02 | FR-07,FR-08 | Search/reputation/safe-fetch adapter contracts and mock tests, SSRF/redirect/DNS negative cases; live integration pending approval. |
| BE-01-04 | M1 | BE | BE-01-03 | FR-09,FR-12 | Grounded rule engine, report/evidence mapping and evaluator; definitive vs abstain, independent assessments. |
| BE-02-01 | M2 | BE | BE-01-04 | FR-04,FR-13,FR-21 | Verification/case schema and private grants, scoped idem, 200 vs 202, no token/PII leak. |
| BE-02-02 | M2 | BE | BE-02-01 | FR-12,NFR-05 | Durable queue/outbox and investigation runs; worker retries, generation lease, structured proposal awaiting review. |
| BE-03-01 | M3 | BE | BE-02-02 | FR-14,FR-19 | Staff auth/session/RBAC/CSRF, audit and login abuse tests. |
| BE-03-02 | M3 | BE | BE-03-01,BE-02-02 | FR-15,FR-23 | Admin review workflow, expected version, approve/close/request-more, immutable audit and outbox; concurrent approval test. |
| BE-03-03 | M3 | BE | BE-03-02,BE-01-01 | FR-11,FR-16,FR-18,FR-23 | Public sanitized projections, explicit publish/retire/correction/revalidate, search/filter, privacy test. |
| BE-04-01 | M4 | BE | BE-03-02 | FR-17,FR-24 | Encrypted contact/consent, safe SMS outbox, adapter/callback/reconciliation, no duplicate or unauthorized message. |
| BE-05-01 | M5 | BE | BE-02-01,BE-04-01 | FR-01,FR-02,FR-03,FR-22 | Single inbound voice adapter/session and tool orchestration; official SDK/signature tests, interrupts, actual engine. |
| BE-05-02 | M5 | BE | BE-05-01 | FR-02,FR-03,FR-19 | Secure voice case handoff, consent, redaction, duplicate/hang-up, call budget and safe fallback; mocks only gate locally. |
| BE-06-01 | M6 | BE | BE-03-03,BE-04-01,BE-05-02 | FR-19,FR-20,NFR-04,NFR-07 | Telemetry/cost caps, retention and security regression, backup/restore plan, metrics API. |
