# Product Requirements Document — v1.0

## Actors
Guest public user (voice/web), Investigator, Administrator. One operator may
hold both staff permissions. Staff use secure authentication; public users do
not register. No separate paid tier. Responsive English UI.

## Functional requirements / acceptance criteria
| ID | Module | Requirement and acceptance test |
|---|---|---|
| FR-01 | SS-01 | Inbound voice agent discloses AI, collects minimal claim category/details, handles clarification/interruptions; a routine supported call returns concise real policy verdict or opens one case. No provider is claimed live until actual call test. |
| FR-02 | SS-01 | Unknown, ambiguous/spoken URL, timeout or user hang-up does not invent a result; ask user to use web for exact URL if needed. Return reference + secure recovery credential/link after committed case; consent before SMS. |
| FR-03 | SS-01 | End call safely on max duration/outage; no outbound calling, arbitrary number dial or recording by default; duplicates/reconnects do not duplicate same operation. |
| FR-04 | SS-02 | Guest submits claim, pasted message or exact suspicious URL; validate size/type, display immediate or pending report, no login/payment. PII prompt/redaction before external tools. |
| FR-05 | SS-03 | Extract claim, subjects, exact/probable URLs, category and uncertainty. Independently assess organisation, announcement, programme, portal/status as applicable. Off-scope gives helpful non-verdict. |
| FR-06 | SS-03 | Evaluate fresh trusted records first; match entity/claim/date exactly, don't reuse lookalike/programme-only verdict for another URL. |
| FR-07 | SS-04 | Retrieve official and approved source evidence; store provenance/date/snippet digest, match claims, handle conflicting or stale facts. Search snippets alone never prove legitimacy or fraud. |
| FR-08 | SS-05 | Normalize URL safely, assess exact path/domain, redirect and impersonation indicators/reputation. Provider unavailable/clean result cannot prove safety. Reject forbidden destinations and redact sensitive query parameters. |
| FR-09 | SS-03 | Return one of four verdicts with explanation, evidence IDs/links, red flags, limitations, date, recommended next steps and per-subject assessments. No ungrounded definitive verdict. |
| FR-10 | SS-06 | Seed curated official source records with source proof/check timestamp, import idempotently; no invented programme facts. Use separate labelled synthetic demo fixtures. |
| FR-11 | SS-06 | Reuse fresh exact-match approved findings; schedule revalidation, expire or retire stale records, create immutable revisions. |
| FR-12 | SS-07 | Insufficient/conflicting evidence queues bounded research once. Agent stores evidence + proposal, never finalises/publicly posts. Retries/timeout visible; no infinite agent loop. |
| FR-13 | SS-08 | Create opaque reference and strong access credential, private report tracker, lifecycle separate from verdict. Wrong secret/expired/revoked access returns safe denial and rate-limits. |
| FR-14 | SS-09 | Admin/investigator login; filter/paginate cases, inspect redacted findings/evidence; investigator may propose/request more, only admin approves closure/publication. |
| FR-15 | SS-09 | Admin approves, revises with justification, rejects or requests more evidence; transaction immutable decision + status + audit + notification outbox; concurrency/version check; only approved findings eligible for registry. |
| FR-16 | SS-09 | Staff curate source trust, registry records, expiry/corrections; changes audited and public revision only after review. |
| FR-17 | SS-10 | Validated E.164 contact + explicit consent; notify on reviewed terminal outcome using safe approved template; no raw claim/URL/PII; durable delivery state and dedupe. Pull still works on failure/revocation. |
| FR-18 | SS-11 | Public searchable registry with category/verdict filters, detail report, evidence+last verified; strictly redacted allowlist projection; stale clearly marked/unpublished when unsupported. |
| FR-19 | SS-12 | Authz, admin auth, private token safety, source/URL isolation, redaction, signature checks, rate limits, secret handling, retention, audit. Test attack/negative paths. |
| FR-20 | SS-13 | Metrics on latency, counts, escalation, provider errors/cost, queue/outbox and review/notification states; do not log content/phone/tokens. |
| FR-21 | SS-02 | Case retrieval with reference + secret via POST; no public reference enumeration, no tokens in URL/analytics; privacy-safe public reports separately. |
| FR-22 | SS-01/02 | Consistent shared result for same fresh evidence, category and exact claim across both channels; no channel-local duplicate verdict logic. |
| FR-23 | SS-09 | Redaction review and explicit public publication selection; never publish raw private submission or contact. Corrections produce superseding revision. |
| FR-24 | SS-10 | SMS notification failure tracked, retried only when safe; consent withdrawal blocks future sends; no notification if no consent. |

## Detailed journeys
### Synchronous web or voice
Collect minimal input -> validate/redact -> extract -> lookup exact fresh cache ->
bounded external checks -> policy evaluate -> evidence-backed report. Respond
200 when complete, 202 when pending (and tell user pending). Do not make claim
about actions that have not committed. For web, show safe official evidence
links not the submitted suspect URL. For voice, speak concise verdict and source
description, offer secure reference for full details. Routine calls target ~90s.

### Unresolved
Persist private case + durable research job/outbox atomically. Initial SUSPICIOUS
or UNVERIFIED only (provisional), provide reference + access secret. Worker
research -> AWAITING_REVIEW; admin can request more or approve result; unresolved
may be CLOSED_INCONCLUSIVE with UNVERIFIED after administrator decision.
Only then final private result and SMS outbox if consent. Explicit publication
approval for sanitized reusable findings, not automatically every private case.

### Guest case access
Generate random public reference and separate high entropy secret. Show secret
once in browser or speak grouped recovery phrase/code on voice (do not store in
transcript); optionally consented SMS sends secure first-party recovery delivery,
not an untrusted link or reference alone. Design secure link flow at M0; prefer
case reference + secret POST, opt-in SMS status only after completion. Never
grant access from caller ID alone. No-contact users can pull with saved secret.
Lost secret: no insecure lookup, recheck new case or operator-assisted verified
recovery outside MVP; disclose expiry.

### Public registry
Search independent public reports by normalized title/org/keyword/category/
verdict. Public results must expose public IDs only; no raw request, private
case ID, personal contacts, tokens, private notes, account IDs or source secrets.
Stale reports clearly dated/limited or hidden. Corrections link revisions.

## Nonfunctional requirements (proposed targets; measure)
NFR-01: cached web p95 <=5s in local/demo target environment; routine voice ~90s,
return pending before blocking a long call. Hard call/agent/provider timeout.
NFR-02: no invented citations or definitive reports without supporting evidence
in labelled evaluation; report precision/recall/abstention and sample size.
NFR-03: mobile 360px+, keyboard, labelled fields, semantic headings and text
verdicts; aim WCAG 2.2 AA, test contrast and focus without claiming certification.
NFR-04: rate limits, separate DB roles, encryption in transit/at rest as deployed,
least privilege, no secrets or raw PII in logs.
NFR-05: durable case/review/outbox data across restarts; idempotent retry; bounded
queue operations with explicit failure. Backup/restore test before public release.
NFR-06: independently degrade missing search/reputation/SMS/voice. Never return
a false green. Document local mock versus live evidence.
NFR-07: application and carrier cost monitoring; configured caps in live mode.
NFR-08: maintain docs, migrations, generated API types, deterministic seed,
automated CI; report exact commands, not percentages without data.

## Out of scope
WhatsApp bot; SMS intake; native app; screenshots/docs/OCR; multilingual/Pidgin;
bank account/transaction checks; recovery/payment; public submissions/forum/
community alerts; law enforcement reporting; all markets outside Nigeria.
