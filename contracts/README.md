# Wire contract
docs/specs/API_CONTRACT.md is the proposed engineering contract. M0 implements
health endpoints and deterministic export from FastAPI to contracts/openapi.json.
Generate web client types from the actual export. Commit generated outputs only
after generation/test; do not hand-write a fake OpenAPI snapshot. CI regenerates
and diffs it, then checks the strict frontend build. Changes require paired
backend/client updates and compatibility review. Use test fixtures only in
explicit test/demo mode. Document provider webhooks from current official docs;
external callback payloads are not the public /api/v1 contract.
