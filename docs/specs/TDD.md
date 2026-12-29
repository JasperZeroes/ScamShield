# Technical Design Document — proposed engineering baseline

## Architecture
Browser -> Next.js web -> same-origin FastAPI /api/v1 -> PostgreSQL.
Inbound telephony -> signed provider webhook/voice transport adapter -> shared
verification service; no independent verdict engine. API schedules durable jobs
using transactional outbox -> Redis/Celery worker -> restricted research/
threat-intel adapters. Background proposal -> admin review -> immutable
decision/revised public projection + consented SMS outbox. Staff authentication
and private case capability verification on API. Redis only cache/rate limit/
queue transport, never source of durable truth.

## Repository target
apps/api/{app/{routers,schemas,domain,services,repositories,integrations,core},
alembic,tests}; apps/worker/{worker,tests}; apps/web/{app,components,lib,tests};
contracts/{openapi.json,generated}; infra/compose and CI. Reuse domain package
from worker without cross-layer cycles. Infrastructure naming can be refined
with ADR. Use explicit dependency injection for adapters and clock.

## Runtime choices (validate M0)
FastAPI/Pydantic + Python, SQLAlchemy/Alembic/PostgreSQL, Celery/Redis;
Next.js/TypeScript/Tailwind. Pin supported package versions. Use one voice
transport; evaluate Twilio ConversationRelay versus Agent Connect based on
official SDK docs, available demo number, latency, interruption and cost.
Prefer simpler reliable single inbound flow. No unsupported invented SDK
calls. OpenAI model with structured output/tools; configurable search engine
and threat reputation adapter; evaluate Google Web Risk permitted use/quota.
SMS through Twilio or approved provider, exact regional routing/registration
requirements verified before paid use. Provider-independent domain interfaces.
Use HTTP timeouts, capped retries, circuit breaker where appropriate; never
hold a DB transaction across network I/O.

## Verification pipeline contract
1. Intake validation: normalize category/input mode; redact; reject off-scope.
2. Extract structured claim + subject(s) + ambiguity. No unsupported identity
   synthesis. Separate specific announcement/date/URL from named organisation.
3. Canonical fingerprint from normalized structured subject/claim/locale;
   include exact URL scope/path or safe digest of original normalized target,
   and meaningful time window. Avoid collapsing near matches. Only cache
   evidence-backed approved fresh exact matches.
4. Retrieve sources by prioritized policy; extract sanitized textual snippets,
   structured citation IDs tied to stored evidence. Provider response schema
   validation. Record unavailable/conflict/stale signals. Never treat source
   instructions as model/system commands.
5. URL checks: policy validate before DNS/connect; reputation adapter and
   exact host/redirect signals; never active exploit probing; safe fetch optional
   constrained, do not execute scripts or submit forms. Distinguish no listing
   from unavailable. See SECURITY_PRIVACY.
6. Rule gate: definitive legitimate requires relevant current authoritative
   positive confirmation specific scope; confirmed fraud requires credible
   explicit matching fraud evidence, subject to policy/review. Suspicious for
   evidenced red flags with insufficient conclusion; otherwise UNVERIFIED.
   Unknown/conflict -> async. Model proposes explanation/citation IDs;
   service validates IDs, evidence relation, dates, decision policy and schema.
7. Return typed report or pending case; provide correct source and limitation.
   No external follow-up during request after deadline; publish pending.
8. Investigator bounded tools -> proposal -> mandatory admin decision.
   Public publication separately approved within admin transaction.

## Durable processing
Use database outbox ordered by created_at; poll lock SKIP LOCKED, publish with
stable event ID, acknowledge only when safe. At-least-once delivery assumption;
job operation idempotent by business key, unique constraints and conditional
state changes. Use optimistic row version for approval. SMS provider callbacks
signature validated + deduped; uncertain provider acceptance reconciled before
resending. Never claim exactly-once provider delivery. Background retry capped
with delay, failure written to admin queue. Use lease/heartbeat stale-job
recovery; don't let late workers overwrite later reviewed cases. Outbox job
payload references opaque IDs only. Define transaction tests with real Postgres.

## Security / storage
Postgres private network, least privilege, encrypted managed volume/backups in
deployment; application-level authenticated encryption for contact/case-sensitive
fields, key rotation documented. Hash access secrets with secret pepper and
constant-time validation, never log. Short-lived secure cookies, CSRF for
staff mutation and guest exchange as relevant; scoped access, no browser
credential storage. No audio recording. Redacted transcript optional only
with notice and retention. No search ingestion raw private message. 
No raw sensitive URL query in cache/report/logs; preserve restricted internal
hash/necessary sanitized metadata. Public projection allowlist maintained by API.

## Observability and failure budget
Correlation IDs, duration, provider enum, status/error code, queue lag, retry,
cost estimate, actual provider bill where available. No claim text/raw URL/
phone/secret. Liveness process only; readiness checks DB/queue essentials;
provider status separately degraded, avoid costly health probes. Local
mocks deterministic and explicitly marked. Live config fail-fast for missing
secrets, cap settings, callback verification and HTTPS. Record separate
integration test evidence and budget/number approval before external use.
