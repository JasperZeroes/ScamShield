# ScamShield v1.0

Before you click. Before you pay. Before you trust.

Nigeria-first, English-only evidence-based scam verification: government
programmes, recruitment and suspicious URLs. Voice hotline + web checker.
This bootstrap creates a documentation-only repository; **no application
has been implemented yet**. No dependencies are installed by the bootstrap.

## Start with Codex
Open this root folder in Codex Desktop. Read AGENTS.md and
docs/specs/INDEX.md. Paste prompts/01-onboard.md for initial read-only review,
then prompts/02-build-m0.md. Use prompts/03-build-next.md and
prompts/04-review-gate.md as work progresses. prompts/GOAL.md is the persistent
goal and its completion criteria; it is not evidence that anything is built.

## Development setup (M0 must implement and validate)
Use Python 3.12 and a supported Node LTS as proposed runtime baselines; record
exact selected versions. M0 establishes lockfiles, local Compose dependencies,
database migrations, configuration validation, CI, seed, test/lint/build,
contract export and health commands. Replace this section with exact commands
tested on a clean checkout. Do not assert commands exist until implemented.
Suggested standard interface: make setup, make up, make migrate, make seed,
make contracts, make lint, make typecheck, make test, make e2e, make down.
Windows/WSL: run from Linux filesystem (e.g. ~/projects/scamshield), not inside
a work VM; open the same directory through Codex Desktop's WSL-capable path.

Copy .env.example to .env only when M0 configuration is implemented.
Use mock mode until owner approves a bounded real provider test. Never commit
credentials, PII, real screenshots/transcripts or raw threat URL parameters.
Review git changes before publishing; choose licence and correct copyright
owner with user approval.
