---
name: scamshield-feature-build
description: Implement a dependency-ready approved ScamShield feature or milestone using the frozen MVP requirements, engineering contracts, feature tracker, security policy and actual test evidence.
---

# Build a feature
1. Read root and scoped AGENTS.md, spec index, STATUS, DECISIONS, EXECUTION_PLAN,
   FEATURE_TRACKER, matching PRD/contract/feature rows and test plan. Inspect
   Git status and dependencies. Plan a minimal coherent slice with IDs, files,
   schema/interface impact, acceptance/negative tests and blocker.
2. Implement shared domain policy, migrations/services/adapters/UI as appropriate.
   No scope creep, no invented provider APIs, no current provider assumption
   without verified docs. Use explicit mock mode for safe local work; secrets
   never collected by this skill.
3. Test evidence gates, stale and conflicting claims, unknown/timeout, token/
   PII/consent, role and publication, SSRF/injection, idempotency and retry/
   concurrency as relevant. Use real local Postgres integration for races.
   Export actual API schema and regenerate web types on contract changes.
4. Run repository's actual lint/typecheck/build/test/migration commands.
   Fix failures or report blockers; no fake success. Real paid calls/SMS,
   external deploy/push/destruction require owner approval.
5. Update STATUS/FEATURE_TRACKER with exact commands/counts, mock vs live
   evidence, limitations; DECISIONS for ADRs, README setup changes. State
   next eligible slice. Review gate before continuing.
