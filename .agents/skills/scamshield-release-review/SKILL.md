---
name: scamshield-release-review
description: Review ScamShield changes or milestone readiness for API compatibility, accurate evidence and verdicts, private case access, mandatory human review, safe URL handling, SMS consent, public registry sanitation and reproducible tests.
---

# Review gate
Read applicable AGENTS.md, specs, tracker, ADRs and actual diff. Review first,
not automatically implement unrelated fixes. Identify blockers by severity
and file/line. Check evidence existence/freshness/claim specificity, fake green/
fraud, incomplete admin approval or projection leakage, raw PII, secret access,
unsafe URL fetch, prompt injection, duplicate events, permission/callback
verification, consent and ambiguous delivery, cost/time caps. Inspect generated
OpenAPI and UI compatibility. Run applicable local tests and compare evidence
with requirements. Distinguish mock/real; no paid calls/SMS/deploy without
approval. Report PASS/FAIL/BLOCKED, actual commands/counts, skipped reasons,
fix recommendations, next eligible IDs. Gate only PASS when acceptance tests
executed. Never approve live requirement from fixtures.
