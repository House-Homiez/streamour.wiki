# Decisions

A short log of technical decisions so nobody (human or Claude) re-opens them by accident. Add a row when something is decided; link the issue or PR. Items marked **proposed** are waiting for Avinh.

| # | Decision | Status | Rationale | Where |
|---|---|---|---|---|
| 1 | MKV is the raw source; HLS is the processed form. MP4 plays directly. | Decided | Matches the existing route and tools. | [[Plan: Owner Media Tools]] |
| 2 | Deploys are manual GitHub Actions on a self-hosted runner; no push-to-main deploys. | Decided (Oct 2026) | Two environments, explicit control. | [[Deploying]] |
| 3 | Generated artifacts go to a writable `/cache` volume, never next to the read-only sources. Production keeps it on the RAID via `CACHE_PATH`. | Decided (Nov 2026) | Production mounts media read-only; keeps sources pristine. Implemented in issue #8. | [[Plan: Foundation]] |
| 4 | Database: Postgres, as a second container in the app's compose project. | Decided (Oct 2026) | Parity with the other apps on the server. | [[Plan: Foundation]] |
| 5 | ORM: Prisma. | Decided (Oct 2026) | Mature migrations story; widely known. | [[Plan: Foundation]] |
| 6 | Email provider: Resend via API, with a `log` mode for dev/staging. | Decided (Oct 2026) | Simple API, free tier covers us; needs SPF/DKIM DNS records (Avinh). | [[Plan: Foundation]] |
| 7 | Verified email is mandatory for every account; Google and phone are optional extras. | Proposed | One reliable identity channel for codes and recovery. | [[Plan: Accounts and Invites]] |
| 8 | Sign-in methods are built in the order email → Google OAuth 2.0 → phone. Phone is deferred until a paid SMS provider is approved; there is no free production SMS API. | Decided (Oct 2026) | Cost and carrier registration. | [[Plan: Sign-in Methods]] |
| 8a | Authenticator app (TOTP) is the free second factor for Switch-with-2FA, alongside email codes. Passkeys may follow. | Decided (Oct 2026) | Free, offline, proves presence at a shared screen. | [[Plan: Sign-in Methods]] |
| 9 | Two roles only: Owner and Member (plus Disabled, and a *device* flag on Members). Invites are owner-only. | Decided (Oct 2026) | Keep authorization simple; add permission flags later if needed. | [[Plan: Accounts and Invites]] |
| 10 | Account switching is Netflix-style profile switching on a shared device (an `acting_as` session scope, audit-logged, auto-revert), not a watch-together feature. Device accounts ship in the first pass. | Decided (Oct 2026) | Three scenarios: brother (view only), partner's iPad (one-tap switch), roommates' TV (switch gated by 2FA). | [[Plan: Friends and Switching]] |
| 11 | 2FA code for switching goes to the account owner, not the device's user. | Decided (Oct 2026) | The owner is the one at the shared screen; an unexpected code tells them someone else tried. | [[Plan: Friends and Switching]] |
| 12 | Media processing runs as an in-process job queue, concurrency 1, backed by a DB table. | Proposed | Simplest deployable; table design allows a separate worker later. | [[Plan: Owner Media Tools]] |
| 13 | Redesign starts with tokens + primitives; page redesigns carry no behaviour changes. | Proposed | New roadmap pages get built once in the new look. | [[Plan: Redesign]] |
| 14 | Live presence ("watching now") is deferred. Friends see each other's show likes/dislikes and comments instead. | Decided (Oct 2026) | Always-on activity is privacy-sensitive and not needed yet; reactions are opt-in by nature. | [[Plan: Friends and Switching]] |
| 15 | Rate limiting uses in-memory counters in the app process, not the database. | Decided (Nov 2026) | One container, so nothing to share; a restart resetting the windows is acceptable. Revisit if the app runs as more than one process. Issue #10. | [[Plan: Foundation]] |
| 16 | Disabled is a `disabled_at` timestamp on the user, not a third role. | Decided (Nov 2026) | A disabled owner or member keeps their role for when they are re-enabled. Issue #11. | [[Plan: Accounts and Invites]] |
| 17 | Unit tests use Vitest (`npm test`), starting with the rules that guard roles. Rules are written as pure functions so they need no database. | Decided (Nov 2026) | The repo had no test runner; Vitest runs TypeScript without extra build setup. Issue #11. | [[Development Workflow]] |
