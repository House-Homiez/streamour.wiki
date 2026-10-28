# Decisions

A short log of technical decisions so nobody (human or Claude) re-opens them by accident. Add a row when something is decided; link the issue or PR. Items marked **proposed** are waiting for Avinh.

| # | Decision | Status | Rationale | Where |
|---|---|---|---|---|
| 1 | MKV is the raw source; HLS is the processed form. MP4 plays directly. | Decided | Matches the existing route and tools. | [[Plan: Owner Media Tools]] |
| 2 | Deploys are manual GitHub Actions on a self-hosted runner; no push-to-main deploys. | Decided (Oct 2026) | Two environments, explicit control. | [[Deploying]] |
| 3 | Generated artifacts go to a writable `/cache` volume, never next to the read-only sources. | Proposed | Production mounts media read-only; keeps sources pristine. | [[Plan: Foundation]] |
| 4 | Database: Postgres sidecar container (vs. SQLite volume). | Proposed | Parity with the other apps on the server; concurrent writers for presence. SQLite would also work at this scale. | [[Plan: Foundation]] |
| 5 | ORM: Prisma (vs. Drizzle). | Proposed | Mature migrations story; fine for this size. | [[Plan: Foundation]] |
| 6 | Email provider: Resend or Postmark via API, with a `log` mode for dev/staging. | Proposed | Simple API, good deliverability; needs DNS records. | [[Plan: Foundation]] |
| 7 | Verified email is mandatory for every account; Google and phone are optional extras. | Proposed | One reliable identity channel for codes and recovery. | [[Plan: Accounts and Invites]] |
| 8 | Phone/SMS sign-in is built last, behind a flag, after Google. | Proposed | Cost and carrier registration; email codes already cover 2FA. | [[Plan: Sign-in Methods]] |
| 9 | Two roles only: Owner and Member (plus Disabled). | Proposed | Keep authorization simple; add permission flags later if needed. | [[Plan: Accounts and Invites]] |
| 10 | "Switching" (formerly impersonate) = a signed-in device acting with another account's progress and continue-watching, under an `acting_as` session scope, audit-logged, with auto-revert. | Decided (Oct 2026) | Three scenarios: brother (view only), partner's iPad (one-tap switch), roommates' TV (switch gated by 2FA). | [[Plan: Friends and Presence]] |
| 11 | 2FA code for switching goes to the account owner, not the device's user. | Decided (Oct 2026) | The owner is the one at the shared screen; an unexpected code tells them someone else tried. | [[Plan: Friends and Presence]] |
| 12 | Media processing runs as an in-process job queue, concurrency 1, backed by a DB table. | Proposed | Simplest deployable; table design allows a separate worker later. | [[Plan: Owner Media Tools]] |
| 13 | Redesign starts with tokens + primitives; page redesigns carry no behaviour changes. | Proposed | New roadmap pages get built once in the new look. | [[Plan: Redesign]] |
