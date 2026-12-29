# Business Requirements Document — ScamShield v1.0
Status: product scope confirmed; technical baselines subject to validation.

## Problem and mission
People encounter unverified government benefits, jobs and suspicious links.
Digging through unreliable announcements is time-consuming; voice access lowers
the barrier for those who cannot or prefer not to type. Provide a fast,
evidence-based independent verification service before users click, pay, apply
or disclose personal information. Do not assert affiliation with government,
employers, banks or law enforcement. No guarantee of safety or reimbursement.

## Stakeholders / users
- Public callers: describe suspicious claim, receive short spoken verdict or case.
- Public web users: submit claim/message/URL, read report, search approved registry.
- Investigators: review research, request additional evidence; cannot approve
  unless also granted administrator role.
- Administrators: approve outcomes, correct/revalidate registry, monitor/audit.
- Operator/owner: costs, release, privacy, source policy and demo acceptance.

## Confirmed decisions
Nigeria initial market; English only; government programmes, recruitment and
suspicious URLs only. Voice-first hotline + web checker, no public registration,
free to users (carrier call charges may apply), secure case tracking + SMS
notification, pre-populated trusted records + live research, searchable public
approved registry. Complex unresolved cases investigated asynchronously by AI
then mandatory administrator approval. Dedicated hackathon demo number;
Nigerian public number conditional on availability. No payment functionality.

## Business rules
BR-01: One claim may yield independent assessments of organisation, programme,
announcement, portal and application status. Never infer link safety from
programme authenticity.
BR-02: Distinguish legitimate, suspicious, confirmed fraudulent and unverified.
Missing evidence is not fraud; negative threat lookup is not proof of legitimacy.
BR-03: Provide attributable evidence, timestamp, limitation, practical next
steps or explicit insufficiency. Evidence must relate to the exact claim.
BR-04: Unknown/conflicting cases enter bounded AI investigation and human review;
no final escalated verdict or public publication before approval.
BR-05: Public registry contains editorially approved, redacted, revalidatable
findings. Private inputs, contacts, call IDs, case tokens stay private.
BR-06: No registration barrier; access by secure private capability/session.
Phone/short reference alone not authorisation.
BR-07: SMS opt-in/consent, no sensitive details or suspect links; pull remains
available when delivery fails.
BR-08: Maintain cost caps and safe outage behaviour. Do not fabricate live checks.
BR-09: No raw audio recording by default; minimum necessary data, redaction,
retention and audited admin access.
BR-10: No financial recovery, transfer verification, law enforcement reporting
or determinations outside agreed categories. Direct users to independently
verified official channels when appropriate without promising remediation.

## Scope of business capability
13 modules SS-01–SS-13: voice AI, web app, verification engine, external evidence,
URL analysis, knowledge registry, investigator, case management, admin,
notifications, public registry, security/privacy, monitoring. See PRD.

## Success
Use actual tests for evidence accuracy/abstention, short routine calls, prompt
response, completed investigations, public/private separation and notification.
Suggested targets: routine voice ~90s, cached web <=5s, no definitive verdict
without evidence, zero invented sources in defined evaluation, no exposure of
private input. Targets are not observed results. Measure with sample size,
environment, p50/p95 where applicable; report costs per channel.
