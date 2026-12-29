# Frontend build plan
Use generated OpenAPI types, no hand invented endpoints. Each screen covers
loading/empty/error/retry, keyboard/mobile, authorization and privacy; prove
actual E2E. If backend dependency is blocked, explicit development fixtures
only (never label live). Read FRONTEND_CONTRACT and PRD.

| ID | Milestone | Layer | Depends on | Requirement IDs | Deliverable and acceptance |
|---|---|---|---|---|---|
| FE-00-01 | M0 | FE | BE-00-03 | NFR-03,NFR-08 | Next.js/TS/Tailwind scaffold, typed transport, lint/build/test; accessible shell. |
| FE-02-01 | M2 | FE | FE-00-01,BE-02-01 | FR-04,FR-09 | Web claim/message/URL form and report; accessibility, states, source dates and limitations. |
| FE-02-02 | M2 | FE | FE-02-01,BE-02-01 | FR-13,FR-21 | Secure case access/track status, expiry, 202 pending, no cached private data. |
| FE-03-01 | M3 | FE | FE-02-02,BE-03-01,BE-03-02 | FR-14,FR-15 | Admin login/queue/review evidence, review actions and versions, RBAC/409 handling. |
| FE-03-02 | M3 | FE | FE-03-01,BE-03-03 | FR-16,FR-23 | Source/registry management, public preview, correction/retire and audit UI. |
| FE-03-03 | M3 | FE | FE-02-01,BE-03-03 | FR-18 | Public search/list/detail/filter/pagination/stale markers; no case IDs or private fields. |
| FE-04-01 | M4 | FE | FE-02-02,BE-04-01 | FR-17,FR-24 | Optional consent/revoke, notification state and fallback; test no consent. |
| FE-05-01 | M5 | FE | FE-02-01,BE-05-01 | FR-01,FR-22 | Configured hotline CTA, same backend results, accessibility, clearly distinguish demo availability. |
| FE-06-01 | M6 | FE | FE-03-02,FE-03-03,FE-04-01,FE-05-01,BE-06-01 | FR-20,NFR-03 | Admin analytics/audit/status, privacy page, cross-screen responsive and accessibility tests. |
