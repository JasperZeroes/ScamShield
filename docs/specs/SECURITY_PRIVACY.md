# Security, privacy and abuse control — MVP requirements

## Threat model / controls
| Threat | Required control and verification |
|---|---|
| SSRF / redirect / DNS rebinding | Restricted egress gateway; parse canonical HTTP(S) only, disallow credentials, unsupported ports/schemes, loopback/link-local/private/reserved/metadata IPs (IPv4/IPv6); resolve all candidates, reject forbidden, bind connection to checked IP/TLS host or use verified safe proxy; revalidate each redirect/hop/resolution; no arbitrary JS, auth cookies or form submission. Test mock local denied without hitting real internal endpoints. |
| Resource exhaustion / malicious response | Request/response size, redirect, decompression, DNS/connect/read/time and concurrency caps; allowlist content types, no executable download; worker isolation and limited permissions. |
| Prompt injection | Treat every retrieved page/message as untrusted quoted data; constrained tool allowlist, schema validation and backend policy; never pass secrets or system instructions to source. Tests with injection fixture and impossible tool IDs. |
| Verdict hallucination / defamation | Specific validated evidence, authoritativeness, freshness/claim matching; no numerical safety assurance, contradictory evidence escalated; mandatory admin review unresolved, explicit publication preview/correction. |
| Insecure case lookup | Opaque random ref + independent >=128-bit secret where possible; secure grouped recovery credential for voice with equivalent entropy or reviewed compensating rate limits; hash using server pepper, expiry/revocation, constant-time compare; POST secret, scoped short-lived session, no raw token URL/log. Uniform invalid response, attempt throttling. |
| Caller spoofing / SMS abuse | Caller ID never auth; validate consent/contact and permitted destination scope, no arbitrary outbound dial or third party SMS. Use inbound number only with explicit consent/validation; web contact confirmation or approved test destinations before real sends. Rate/cost cap, dedupe, withdrawal. |
| Admin compromise | Strong password hashing or vetted auth, MFA recommended before public deployment, session expiry/revocation, HttpOnly Secure SameSite, CSRF, role checks server-side, audit, login lockout/rate limits. No default prod password. |
| Callback tamper/replay | Verify provider signature against exact required raw URL/body via official SDK, strict origin config, replay/dedupe ID, transactional allowed transition, invalid signature denied. |
| PII / credential leak | Detect/redact OTP, account/password/ID/email/phone when not needed; don't pass raw to external provider/model/log. Contact separately encrypted; no default audio recording. Private no-store, safe DTO allowlist, no third-party tracking/private search indexing. |
| Public projection leak | Separate read models; allowlist sanitized title/evidence/dates/actions, redact before preview; never internal IDs/raw input/tokens/contact/notes. Assert recursive absence of sensitive fields. |
| SQL/XSS/CSRF | ORM parameterization; escape and sanitize rendered data, no unsafe HTML, vetted links, CSP and secure headers, cookies+CSRF, validate length/enums/pagination. |
| Queue and concurrency | Idempotency and DB constraints, state/version guards, bounded retries with durable outbox; late agent result cannot overwrite terminal state. Reconcile ambiguous SMS acceptance. |
| Unbounded provider spend | Explicit live approval and daily caps, per-call max time, tool/search limits, per-user/IP limits, SMS contact cap; alert and degrade safely on exhaustion. |

## Privacy policy requirements
Tell user AI/independence, purpose, minimum collected details, SMS opt-in,
retention and contact; no recording by default. Redact before external calls
and before durable logs. Use minimal necessary operational metadata.
Proposed retention defaults in DATABASE_CONTRACT; validate Nigeria data
protection, telephony/SMS/consent, vendor data processing/location and
retention obligations before real deployment. This spec is not a legal
certification. Provide documented deletion/withdrawal process, approved
retention cleanup, access reviews, backup restore and incident response.
No real sensitive data in fixtures, repositories, issue trackers or agent input.
No secrets in Git/client bundles; use environment/secret manager, scan CI,
rotate compromised secret, never echo values. Live TLS, restrict DB/Redis,
restrict staff access, verify backups. Logging redacted correlation IDs only.

## Release blockers
Any private access bypass, unreviewed public finding, raw secret/PII leak,
arbitrary fetch/SSRF path, unverified signature, fabricated decisive evidence,
unbounded live spend or mock presented as live blocks release. Review actual
code and tests. Owner approves real external calls/SMS/deployment only after
provider limits, number availability, regional requirements and terms validated.
