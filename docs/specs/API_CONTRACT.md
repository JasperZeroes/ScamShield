# API contract — v1.0 proposed
Base /api/v1; JSON, UTF-8, snake_case, UTC ISO/RFC3339, UUID internal IDs.
Public IDs and case refs opaque. Explicit enum values in DATABASE_CONTRACT.
Generated FastAPI OpenAPI is actual wire contract; review before changing.
Use same-origin API gateway/proxy for web, no browser provider credentials.

## Common shapes
VerificationCreate: {input_mode, input_text, category_hint?: enum,
  notification?: {phone_e164, consent:true, consent_version}}
input_text: 1–4000 chars proposed, exact URL mode <=2048; validate/redact.
Do not make users supply known-sensitive info; no contact field on public report.
Idempotency-Key header random per submit; same scoped key + same body returns
same result; changed body 409; retained bounded period, do not globally expose
earlier private secret across callers. Secure idempotent credential delivery
design in M0 (session-bound response or rotate/reissue only with proof).
Report: {report_id, category, verdict, provisional, title, summary, rationale,
  subject_assessments:[{subject_type, label, verdict, explanation,evidence_ids}],
  evidence:[{id,source_kind,title,safe_source_url?,published_at?,retrieved_at,
  relation}], red_flags:[], limitations:[], recommendations:[], verified_at,
  valid_until?, case?:{reference,status}, demo_mode}
Pending: {category, provisional_verdict, status, reference, access_secret
  (initial private response once only), expires_at, message}
CaseView: {reference, status, provisional_verdict, final_report?, updated_at,
  review_pending, notification_status?}; no contact or staff PII.
PublicRegistryItem: {public_id,title,category,verdict,summary,verified_at,
  valid_until,publication_status,demo_mode}; detail adds safe sources,
  sanitized assessments/limitations/actions and revision date. No internal IDs.
Error envelope: {error:{code,message,field_errors?:[],correlation_id}}; stable
codes VALIDATION_ERROR, OUT_OF_SCOPE, RATE_LIMITED, ACCESS_DENIED,
NOT_FOUND, CONFLICT, PROVIDER_UNAVAILABLE, CASE_PENDING, INTERNAL_ERROR.
HTTP: 400 malformed, 401 unauthenticated, 403 role denial, 404 safe missing
(including invalid private reference+secret), 409 stale version/idem conflict,
422 semantic validation, 429 throttle (Retry-After), 503 dependency unavailable.

## Public & case endpoints
| Method/path | Input | Output/auth |
|---|---|---|
| GET /health/live | none | 200 process; no sensitive detail |
| GET /health/ready | none | 200 or 503; dependency readiness |
| POST /verifications | VerificationCreate + Idempotency-Key | 200 report or 202 pending, guest; bounded latency; off-scope 422 |
| POST /cases/access | {reference,access_secret} | 200 scoped short-lived secure HttpOnly session or safe 404; rate limited |
| GET /cases/{reference} | scoped session | 200 CaseView; no private caching |
| POST /cases/{reference}/consent | {phone_e164,consent:true,consent_version} | 200 status; scoped access, validate/confirm destination |
| DELETE /cases/{reference}/consent | scoped session | 204; revoke future notification |
| GET /registry | q, category, verdict, page, page_size | public filtered/paginated sanitized list; default 20 max 50 |
| GET /registry/{public_id} | public ID | safe report detail; stale label or 404 retired |

Receipt handling: if web initial response lost, idempotent replay only to
same validated guest scope; never reveal a case credential to arbitrary key
holder. Voice delivery of secret respects redaction and opt-in; design secure
grouped code or first-party link with audited entropy and expiry, not caller ID.

## Admin endpoints
| Method/path | Input | Output |
|---|---|---|
| POST /admin/auth/login | validated staff credentials | session; abuse protected |
| POST /admin/auth/logout | CSRF/session | revoke, 204 |
| GET /admin/me | session | current permissions |
| GET /admin/cases | status, category, q, page, page_size | redacted case list |
| GET /admin/cases/{id} | staff authorised | case, evidence, proposals, version, audit metadata |
| POST /admin/cases/{id}/assign | assignee_id, expected_version | updated case |
| POST /admin/cases/{id}/retry | expected_version, reason | accepted, new generation |
| POST /admin/cases/{id}/review | action, expected_version, reason, verdict?, selected_evidence_ids?, publish_public?, sanitized_public_fields? | 200 committed state; ADMIN for approval/closure/publication; 409 stale |
| GET/POST /admin/sources | CRUD list/create with trust evidence | admin only mutation |
| PATCH /admin/sources/{id} | versioned fields, reason | updated source |
| GET/POST /admin/registry | list / create reviewed draft | staff read, admin write |
| POST /admin/registry/{id}/publish | expected_version, reason, approved sanitized revision | admin only |
| POST /admin/registry/{id}/retire | expected_version, reason | admin only |
| POST /admin/registry/{id}/revalidate | expected_version, reason | queued controlled review |
| GET /admin/metrics | date range | aggregate metrics, no raw PII |
| GET /admin/audit | filters | minimal audited staff access |

List pagination shape {items,page,page_size,total}. Bound q length/ranges;
use index and escaping. Review action REQUEST_MORE, APPROVE, CLOSE_INCONCLUSIVE;
reject unsupported verdict/evidence mismatch, require reason for manual
correction. Investigator can request more if authorised, cannot approve.
Admin cookie security, CSRF, RBAC server-side. No bulk arbitrary status edit.

## Internal integrations
Signed inbound voice start/status/transport endpoints and SMS status callback
paths selected in M0 using official provider docs. Verify signatures on exact
provider expected URL/body, use HTTPS/public origin configuration, reject
bad signatures/replays and dedupe receipt. Session-scoped voice tool API not
public unauthenticated. Task queue/outbox payload IDs, not external HTTP if
worker shares domain package. Do not invent Twilio fields or routes/API names.

## Contract tests
Check 200 vs 202, invalid/oversized/off-scope input, double submit, token
expiry/replay, private/public separation, role and CSRF, concurrent approval,
queue retries, SMS consent, signature invalid/duplicate/late, stale cache,
provider unavailable, OpenAPI export/client generation and frontend compatibility.
