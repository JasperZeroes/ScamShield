# Testing and quality plan

## Tests per layer
- Unit: normalize claim/URL, fingerprint exactness and expiry, source trust,
  verdict rules, evidence-ID validation, consent, access expiry, allowed
  transitions, policy caps, redaction; mocked deterministic adapters/clock.
- DB/queue integration (real Postgres/Redis): migrations up/down where safe,
  idempotent seed, unique request, concurrent approval (one winner), outbox
  retry/restart, stale worker, failed job + retry, SMS opt-out and duplicate
  callback, private capability expiry. No network in default suite.
- API: success/pending/invalid/off-scope/413 or 422 limit, missing/invalid
  token, 401/403/404/409/429/503, CSRF, guest replay, public projection leakage,
  filter/pagination, safe errors/no PII, contract export.
- Provider contract tests: typed adapters and deterministic fixtures for
  positive/negative/unavailable, signature and duplicate/late events,
  interruption/hang-up, cost/time caps, unknown SMS outcomes. Do not simulate
  live success in live mode.
- Frontend: strict types, build, keyboard/contrast/mobile, claim tabs,
  pending vs final, evidence labels, stale markers, form validation and
  server errors, no browser cached private data, admin role guard/409, safe links.
- E2E browser (mock provider, real API/DB): legitimate scoped fixture, fake
  recruitment match, legitimate org + spoof URL, unknown -> research -> admin
  approval -> private report -> outbox SMS fixture + public registry -> fresh
  cache on repeated exact check; unconfirmed closure, privacy and opt-out.
- AI evaluation: Versioned labelled dataset of at least 30 proposed diverse
  synthetic cases plus independently verified date-stamped public examples
  if allowed. Cases: positive/negative, lookalike, stale, mismatch, rumor,
  uncertain spoken URL, off-scope, reputation no-match/unavailable, fabricated
  citation, prompt injection, conflicting sources. Score verdict by expected
  subject/allowed abstention; evidence attribution accuracy, invented source
  count, false-legitimate and false-fraud, escalation and refusal. Report
  counts and disagreements, not fabricated benchmark or guarantees.
- Live smoke (owner-approved bounded test): one actual inbound demo call
  including audio/interruptions and case flow; real source retrieval + URL
  provider guarded; one consented SMS to allowed test phone and callback,
  receipt/delivery evidence; inspect actual deployed browser. Record date/time,
  provider mode, redacted evidence, approximate cost. No real victim data;
  do not mark live verified with mocks. Respect operator cap.

## Test records
For each feature ID: command, environment, commit/diff reference, counts,
PASS/FAIL/BLOCKED, skipped reason, evidence link or safe logs, remediation.
Do not suppress failures to pass CI. No fabricated fixtures used as real
public findings. Routine latency sample with p50/p95 and n (target not promise).
Release blocked by security/privacy/approval/evidence failures. Review
TEST_PLAN acceptance matrices, feature tracker, deployment/demo checklist.
