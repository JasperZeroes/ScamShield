# Decision ledger
## Approved product decisions
D-001 Nigeria-first, English-only.
D-002 government programme, recruitment and URL verification.
D-003 primary inbound AI voice hotline + web claim/message/URL checker.
D-004 no public registration, free; carrier call charges may apply.
D-005 four verdicts independent of case lifecycle.
D-006 background AI investigation + mandatory administrator review on unresolved.
D-007 private secure case tracker + consented SMS completion notification.
D-008 pre-populate trusted records + live research and revalidation.
D-009 searchable public approved redacted registry.
D-010 dedicated hackathon demo number; Nigerian public number conditional.
D-011 no WhatsApp, SMS intake, OCR, multilingual, bank/payment or later scope.

## Proposed engineering ADRs to validate in M0
| ADR | Decision | Default / required evidence |
|---|---|---|
| ADR-001 | Stack and pinned versions | FastAPI/Postgres/SQLAlchemy/Alembic/Celery/Redis + Next.js/TS/Tailwind; test compat and WSL |
| ADR-002 | Twilio transport | Evaluate ConversationRelay/Agent Connect official docs and demo inbound availability, select one |
| ADR-003 | Evidence, threat and LLM | Verify current terms, credentials, pricing/quotas/latency; structured adapters; no fake calls |
| ADR-004 | Private access and staff auth | Entropy, voice delivery, guest idempotent receipt, short-lived scoped session, RBAC, CSRF |
| ADR-005 | Safe retrieval | Restricted egress, URL normalization, redirects/DNS, safe source citation and isolation |
| ADR-006 | Privacy and retention | Minimal redacted data, consent validation, purge, provider processing and jurisdiction review |
| ADR-007 | Review/state/outbox | Transaction boundaries, concurrency, policy versions, publication approval, retry reconciliation |
| ADR-008 | Costs and deploy | Approved host/number/caps, mock vs live, demo duration/rules, license and owner |
| ADR-009 | Public projections and revalidation | Explicit sanitization, cache TTL, stale/retire revisions |

Record changed decisions with date, context, options, decision, rationale,
consequences, owner approval where needed, affected feature IDs and tests.
Do not mark proposed architecture as already approved or tested. Routine
compatible engineering choices can be made by Codex and documented; changes
to owner-approved scope, paid actions, legal/privacy risk or unsafe behaviour
require owner decision.
