# Backend instructions
Inherit root AGENTS.md. Read PRD, TDD, DATABASE_CONTRACT, API_CONTRACT,
BACKEND_BUILD_PLAN and SECURITY_PRIVACY. Keep FastAPI routers thin; validated
Pydantic schemas, service/domain policy, repositories, DB and provider adapters.
snake_case wire fields/modules/functions; PascalCase classes; UPPER_SNAKE_CASE
enum members and constants. UUID internal IDs; opaque public refs; UTC RFC3339.
SQLAlchemy/Alembic migrations; PostgreSQL authoritative durable state. All
write transitions transactional, concurrency-safe and auditable. Use server-
side authentication/authorisation, CSRF controls for cookie auth, no arbitrary
admin update route, explicit allowlisted public DTO. Use scoped idempotency keys,
body digest conflict detection, transactional outbox and conditional updates.
Map expected errors to stable API error contract. No raw exceptions/PII returned.
Provider adapters fail closed; network egress in restricted worker/adapter,
no provider call under DB lock. Export actual OpenAPI, regenerate typed clients
on contract changes; use real PostgreSQL/Redis integration tests for races.
