# Frontend instructions
Inherit root AGENTS.md; consult FRONTEND_CONTRACT, FRONTEND_BUILD_PLAN, PRD,
API_CONTRACT and SECURITY_PRIVACY. Next.js App Router/strict TypeScript/Tailwind;
kebab-case files, PascalCase components, camelCase hooks/functions, wire
snake_case untouched. Use generated API types and same-origin trusted transport.
Never expose provider secrets, private cases in static caches or raw submitted
URLs in link hrefs. No localStorage/sessionStorage for access credentials.
Exchange private case secret for short-lived scoped secure HttpOnly session
(or one-time POST with no persistent client storage); no token in query strings,
analytics or referrers. Admin permissions enforced server-side; no flash of
private data. Every screen supports keyboard, mobile, loading/empty/error and
retry states. Accessible text verdicts, not colour alone. Handle 401,403,404,
409,422,429,503. Display source dates, limitations, evidence, current stale status
and status separately. Never say 'safe', 'guaranteed' or 'approved' before commit.
