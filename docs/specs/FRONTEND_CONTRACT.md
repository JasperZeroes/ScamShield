# Frontend contract
Responsive production-style interface; original ScamShield brand, calm trust-
oriented navy/white with accessible green/amber/red labels, no misleading badge,
no claim guarantee or affiliation. No copied proprietary design.

| Route | Screen and behaviour |
|---|---|
| / | Clear headline, verification form tabs Claim/Message/URL, consent optional, call CTA with configured demo number only, privacy note |
| /verify | Submission/report screen; loading bounded, validation, 200 report vs 202 case pending, evidence limitations; preserve input safely and avoid logging |
| /case | Secure reference + access secret POST form; no tokens in URLs |
| /case/[reference] | Protected case status/report with refresh, notification consent/revoke, expiry notice; no shared caching |
| /registry | Search, filters, date, pagination, stale markers; public list only |
| /registry/[public_id] | Approved sanitized detail, safe sources, limitations, verified date |
| /privacy | Plain language data purpose, consent, retention and contact policy |
| /admin/login | Secure authentication |
| /admin | Aggregate dashboard and review queue |
| /admin/cases/[id] | Redacted inputs, proposals, evidence, verdict/approval/close/request-more, sanitized public preview, concurrency conflict handling |
| /admin/sources | Trusted source list and audited management |
| /admin/registry | Draft/review/publish/retire/revalidate approved sanitized records |
| /admin/audit | Restricted audit and status/notification/queue visibility |

No registration, paywall, uploads, native app, community forum or SMS intake.
Use generated types, typed transport, React components with accessible controls.
Evidence source links only approved safe public sources, not suspect target; show
suspect target as inert redacted text. No HTML injection, raw model Markdown
rendering without sanitization, third-party tracking on private pages.
No provider secrets NEXT_PUBLIC, no localStorage tokens, cache-control no-store
on reports/admin/private state. Admin guarded server-side. Secure session and
CSRF managed coherently with API. 
UX: explicit input limits, no credentials/OTP warning, error summary, retry
only same idempotency key if same submission, consent unchecked by default.
Verdict and investigation status displayed separately. Pending clearly not final.
Report shows subject-specific assessments, date, evidence quality, action;
unverified not fraud; clean URL lookup not safety. On public search empty
state guide user to verify, never say no fraud found. SMS failure still show
pull path. Every async screen skeleton/error/empty/success; no placeholder
statistics in live mode. Test 360px/desktop, keyboard/focus, contrast, screen
reader names, safe link rendering, privacy/cache, stale cases, auth denial.
