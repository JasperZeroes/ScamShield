# Specification index — baseline v1.0

| File | Purpose |
|---|---|
| BRD.md | Owner-confirmed product scope, users, business boundaries |
| PRD.md | Functional/nonfunctional requirements, acceptance criteria |
| TDD.md | Proposed architecture and runtime integration design |
| DATABASE_CONTRACT.md | Canonical logical entities, enums, constraints, state transitions |
| API_CONTRACT.md | Public/private/admin API and shared DTO conventions |
| FRONTEND_CONTRACT.md | Routes, UX, transport, accessibility |
| AI_AGENT_SPEC.md | Voice + investigation behaviour, tool boundaries, evidence rules |
| SECURITY_PRIVACY.md | Threat model, privacy, safe fetch and audit controls |
| BACKEND_BUILD_PLAN.md | Backend milestones, dependency-ready slices |
| FRONTEND_BUILD_PLAN.md | Frontend milestones and acceptance tests |
| TEST_PLAN.md | Unit/integration/E2E/AI/live validation |
| DEPLOYMENT_PLAN.md | Environments, CI, deployment readiness, fallback |
| DEMO_PLAN.md | Hackathon demonstration and acceptance gate |
| ROADMAP.md | MVP freeze and deferred scope |
| ../DECISIONS.md | Scope and engineering ADR ledger |
| ../EXECUTION_PLAN.md | Ordered milestone gates |
| ../FEATURE_TRACKER.md | Feature-level verification evidence |
| ../STATUS.md | Current checkpoint and blockers |

Scope decisions are confirmed by owner in the product discussion. These newly
authored technical documents are an implementation baseline, not an external
compliance certification or completed project. Engineering defaults marked
proposed must be validated in M0. Precedence: approved product scope > PRD >
reviewed engineering ADRs/contracts > implementation. Generated OpenAPI governs
actual wire format; if inconsistent with approved contract, fix the implementation
rather than treating drift as authorised. Record conflicts and seek decisions.
