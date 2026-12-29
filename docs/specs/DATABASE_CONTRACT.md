# Database schema contract — proposed, migration-controlled

## Conventions
PostgreSQL; UUID primary keys unless explicit opaque string, snake_case names,
UTC timestamptz, created_at/updated_at, version integer for concurrent mutable
rows. Preserve immutable evidence and review history. Constraints, FKs and
indexed search columns; no cascade deleting audit/decision history. JSONB only
for versioned structured extraction/assessment/provider metadata, validated in
app. Use migrations and actual constraints, not ORM-only conventions. No raw
phone in public data; encrypted contact and HMAC lookup where needed.
All IDs internal unless named public_ref/public_id. Use separate public DTO.

## Enums
category: GOVERNMENT_PROGRAMME | RECRUITMENT | SUSPICIOUS_URL
channel: VOICE | WEB
input_mode: CLAIM | MESSAGE | URL
verdict: VERIFIED_LEGITIMATE | SUSPICIOUS | CONFIRMED_FRAUDULENT | UNVERIFIED
case_status: SUBMITTED | INVESTIGATING | AWAITING_REVIEW |
  ADDITIONAL_EVIDENCE_REQUIRED | RESOLVED | CLOSED_INCONCLUSIVE | FAILED
role: INVESTIGATOR | ADMIN
source_kind: OFFICIAL | ADVISORY | THREAT_INTEL | FACT_CHECK | NEWS | COMMUNITY
publication_status: DRAFT | PUBLISHED | STALE | RETIRED
job_status: PENDING | RUNNING | SUCCEEDED | RETRY | FAILED
notification_status: PENDING | SENDING | SENT | DELIVERED |
  FAILED | UNKNOWN | CANCELLED
subject_type: ORGANISATION | PROGRAMME | ANNOUNCEMENT | PORTAL | APPLICATION_STATUS
source_status: TRUSTED | RESTRICTED | DISABLED
provider_mode: MOCK | LIVE (configuration, not user-selectable)

## Logical entities
| Table | Key columns / constraints |
|---|---|
| staff_users | id, email unique normalized, password_hash or verified auth subject, role/active, last_login_at; no default credentials |
| staff_sessions | id, user_id FK, token_hash unique, expires_at, revoked_at; omit if reviewed auth provider owns sessions |
| organisations | id, display_name, normalized_name, verified_domains (normalized relations preferred), country, active; indexes name |
| trusted_sources | id, organisation_id nullable, canonical_domain, source_kind/status, trust_scope, reviewed_by nullable, proof_evidence_id nullable, last_reviewed_at; unique domain+scope |
| programmes | id, organisation_id, title, category, external_ref nullable, official_portal nullable sanitized, opens_at/closes_at nullable, state/last_checked_at; unique source+external_ref where known |
| verification_requests | id, channel, input_mode, category nullable, redacted_input, normalized_claim JSONB, fingerprint, source_session_id nullable, request_scope, idempotency_key_hash, request_body_hash, created_at, expires_at; unique scoped idem key; indexes fingerprint & time |
| verification_reports | id, request_id FK, case_id nullable, verdict, provisional, summary, rationale, red_flags JSONB, limitations JSONB, recommendations JSONB, subject_assessments JSONB, verified_at, valid_until, policy_version, revision; unique request_id+revision; immutable revisions |
| evidence | id, source_id nullable, source_kind, safe_source_url, source_title, excerpt_redacted, observed_at, published_at nullable, retrieved_at, content_digest, provider, outcome, trust_scope, validity_until, provenance JSONB; immutable; indexes source/retrieval/digest |
| report_evidence | report_id, evidence_id, relation/support_scope, primary key pair; relation SUPPORTS/CONTRADICTS/CONTEXT |
| investigation_cases | id, request_id unique FK, public_ref unique unpredictable, status, provisional_verdict, final_report_id nullable, assigned_staff_id nullable, version, last_error_code nullable, created_at, updated_at, closed_at nullable; indexes status+updated_at, assigned staff |
| case_access_grants | id, case_id FK, secret_hash unique, expires_at, revoked_at, created_at; tokens generated securely, plaintext never persisted; rate limit at API |
| investigation_runs | id, case_id FK, generation, attempt, status, model_id nullable, policy_version, result_summary, proposed_verdict nullable, error_code nullable, lease_until, started_at/finished_at; unique case+generation+attempt |
| investigation_evidence | run_id, evidence_id, relation; unique pair |
| review_decisions | id, case_id, run_id nullable, reviewer_id, expected_version, action, approved_verdict nullable, reason_redacted, report_id nullable, publish_requested boolean, created_at; append-only; unique case+expected_version |
| registry_entries | id, public_id unique random, fingerprint, category, title, current_revision_id nullable, publication_status, next_revalidate_at, version; indexes category/verdict projection/date; unique current canonical fingerprint subject |
| registry_revisions | id, registry_id, report_id, reviewed_by, sanitized_title/summary, public_verdict, public_assessments JSONB, public_sources JSONB, limitations/recommendations JSONB, verified_at, valid_until, supersedes_id nullable, created_at; append-only; never expose report_id |
| contact_consents | id, request_id or case_id (controlled attach), destination_ciphertext, destination_hmac, channel SMS, consent_version, consented_at, revoked_at nullable, validation_state; check valid contact before send |
| voice_sessions | id, provider_call_id unique protected, channel, request_id nullable, state, duration_seconds, ended_at, notice_version, transcript_redacted nullable, retention_until; no audio |
| notification_deliveries | id, case_id, review_id, consent_id, template_id, idempotency_key unique, status, provider_message_id nullable unique, attempt_count, last_error_code, timestamps; no raw recipient/text secrets |
| outbox_events | id, aggregate_type/id, event_type, operation_key unique, payload IDs-only JSONB, created_at, available_at, status, attempts, lease_until, processed_at |
| webhook_receipts | id, provider, event_type, provider_event_id/hash, created_at, status; unique provider+event_type+event_id; no raw body in log |
| audit_events | id, actor_id nullable, actor_type, action, subject_type/id, safe_metadata JSONB, correlation_id, created_at; append-only, no raw content/secrets |
| job_runs | id, job_key unique, kind, status, generation, attempts, lease_until, error_code, updated_at; reconcile durable job/outbox |

M0 may normalize domain and assessment tables, record ADR before implementation.
Use fixture examples with .invalid domains, explicitly synthetic and non-live.
Never seed claims about actual programmes without verified current source proof.

## State machine
SUBMITTED -> INVESTIGATING -> AWAITING_REVIEW.
INVESTIGATING -> FAILED on exhausted technical error.
FAILED -> INVESTIGATING only controlled retry with new generation.
AWAITING_REVIEW -> ADDITIONAL_EVIDENCE_REQUIRED -> INVESTIGATING.
AWAITING_REVIEW -> RESOLVED on admin approval of evidence-supported verdict
or -> CLOSED_INCONCLUSIVE on admin approval of UNVERIFIED disposition.
Terminal statuses not silently reopened by late jobs; correction is new reviewed
revision, revalidation case or explicit new generation under ADR. Initial
provisional verdict SUSPICIOUS/UNVERIFIED only; not publication eligibility.
Use row-version match + transaction for approve/report/registry/outbox/audit.
Require adequate evidence and reviewer role for definitive reports. Public
publication explicit admin selection, registry corrections immutable revisions.
Notification delivery status is separate from case status; FAILED/UNKNOWN
never changes case verdict. Late callbacks update only allowed delivery states.

## Retention (proposed safe defaults; validate applicable law at M0)
Raw input transient/redacted before persistence/model; no audio; redacted
private submissions default 30–90 days (policy chosen in ADR); contact data
purged after purpose/retention expiry; secure access grants default 7 days with
expiry messaging; audit safe metadata retained according to approved policy.
Public approved redacted findings and evidence proof retained/revalidated,
withdraw when unsupported. Document deletion/backup retention and legal holds;
don't destroy audit or user's data without authorised retention mechanism.
