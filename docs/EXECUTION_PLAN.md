# Execution plan — dependency gates
Start M0; local implementation may progress across passed gates only within
authorised work. Review actual diff/tests and update STATUS after each gate.
Do not stop unnecessarily for routine compatible coding choices; stop for
material scope/safety conflict, real billable actions, unavailable credentials,
publication/deployment or unmet gate. Keep test evidence separate from plans.

| Milestone | Focus | Gate |
|---|---|---|
| M0 | Foundation | Validated choices/ADRs, runtime locks, Compose, migrations, generated contracts, frontend skeleton, config and CI. |
| M1 | Evidence and policy engine | Fresh exact-match evidence, trust policy, safe URL adapters, robust verdict gates. |
| M2 | Web verification and case research | Guest check, protected case access, async research proposal, no public publication. |
| M3 | Human review and public registry | RBAC, audited review, explicit sanitized public projection, search and revalidation. |
| M4 | SMS notification | Consent, delivery lifecycle, idempotency, pull fallback; mock gate only. |
| M5 | Inbound voice AI | Single transport and shared engine, interruptions/hang-up, secure case/SMS handoff; mock gate only. |
| M6 | Hardening and acceptance | Telemetry, privacy/retention/security, E2E+AI eval, complete local feature evidence. |
| M7 | Live demo and release | Owner-authorised staging, actual inbound number, live sources, SMS, checks and judging access. |

M0–M6 local safe mock mode: can build and verify deterministic unit/integration
features without spending live credits. M7 cannot be marked VERIFIED until
real smoke authorised and executed. If number or SMS unavailable, report
BLOCKED and demonstrate mock path without claiming requirement complete.
For each gate: read STATUS and feature dependencies, verify changed contracts,
execute relevant commands, record exact counts/failures, review privacy/security,
state next eligible IDs. Use prompts/04-review-gate.md and release-review skill.
