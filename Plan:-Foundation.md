# Plan: Foundation

Prerequisites shared by everything on the [[Roadmap]]. Not user-visible on its own, except that watch progress starts following you between devices.

## What exists today

*This is the starting point the plan was written against (October 2026). Everything in the Design section has since shipped except backups; see [[Architecture]] for the current state.*

- Auth is one shared password (`AUTH_PASSWORD`) and a 7-day cookie checked by `middleware.ts`.
- No database. Watch progress, continue-watching, volume and subtitle settings live in the browser's `localStorage`.
- The media folder is mounted **read-only** into the container. HLS output (`<file>.mkv.hls/`) is written next to the source, which cannot work in production as mounted.
- No outbound email or SMS.

## Goals

1. A database with migrations that run on deploy.
2. Real sessions: per-user, revocable, with "sign out everywhere".
3. Outbound email (invites, verification, codes).
4. Watch progress and continue-watching stored server-side per user, with a one-time import of each browser's existing `localStorage` data on first sign-in.
5. A writable location for generated artifacts (HLS, thumbnails) separate from the read-only source library.
6. Backups of the database.

## Design

### Database

**Postgres**, decided. "Sidecar" just means a second container in the same `docker-compose.yml` as the app: the app container talks to a `postgres` container over the compose network, and the data lives in a named Docker volume. This is how the other apps on the server are deployed (each has its own Postgres on its own host port), so the operational pattern, backups and port allocation already exist.

- ORM: **Prisma** (schema file, generated client, `prisma migrate deploy` on container start). Decided.
- Migrations run from the container entrypoint before Next starts, so a deploy of a branch with a migration is self-contained.
- The staging compose override gets its own Postgres so staging can run migrations without touching production data. Staging DB is seeded with a fresh owner account, not a copy of production.

Core tables (full detail on the feature pages):

```
users            id, email, email_verified_at, display_name, avatar, password_hash?, role, created_at
sessions         id, user_id, token_hash, created_at, last_seen_at, expires_at, user_agent, ip
invites          (see Accounts and Invites)
verification_codes  user_id, channel (email|sms), code_hash, purpose, expires_at, consumed_at
watch_progress   user_id, episode_key, position_s, duration_s, updated_at
recently_played  user_id, show_id, episode_key, last_played_at
show_reactions / comments / friendships   (see Friends and Switching)
settings         user_id, key, value   (volume, subtitle prefs)
```

`episode_key` is the media-relative path (`Show/Season 1/01 - Name.mkv`), the same thing the URLs already use. If a file is renamed the progress is orphaned; acceptable.

### Sessions

- Opaque random token in an `HttpOnly; Secure; SameSite=Lax` cookie; the DB stores its hash.
- Sliding expiry: 30 days idle, refreshed on use. Settings page lists active sessions with a revoke button and "sign out everywhere".
- `middleware.ts` keeps doing the cheap check (cookie present); route handlers and server components load the session from the DB via one helper (`lib/auth.ts`).
- Rate limiting on sign-in and code endpoints from day one. The access logs already show bots probing `/api/.env`.

### Email

Transactional email through **Resend**'s API (decided). Templates: invite, verify email, sign-in/2FA code, "new sign-in on your account". From-address on the `streamour.net` domain, which needs SPF/DKIM DNS records in Cloudflare (Avinh).

A `MAIL_PROVIDER=log` mode writes emails to the container log instead of sending, for development and staging.

### Writable cache volume

A second volume, `/cache`, writable by the app, holding `hls/` and `thumbnails/` mirrored by media path. The HLS route and scanner look in `/cache` first, then fall back to the legacy `<file>.hls/` next to the source for anything already generated. On the server this is a directory on the RAID, not the small root disk.

### Progress import

On first sign-in from a browser that has the old `localStorage` keys, the client posts them once to `/api/me/import-legacy`, the server merges (keeping the furthest position), and the client clears the keys. Covers the household's existing devices without anyone losing their place.

### Backups

Nightly `pg_dump` to the RAID, 14 days retained, run by cron on the server (the same mechanism the other apps use). Restore procedure documented on [[Home Server]].

## Deployment changes

- `docker-compose.yml`: add `postgres` service, `db_data` volume, `cache` volume, `DATABASE_URL`, `MAIL_*`, `APP_URL`.
- `docker-compose.staging.yml`: separate Postgres container and volume, separate ports (claim them in the server registry).
- Deploy workflows: no change in shape; the entrypoint runs migrations. The staging workflow tears down the staging DB volume with the container.
- A new environment variable list in the README and `.env.example`.

## Open questions

- ~~Postgres vs SQLite.~~ Postgres. Decided.
- ~~Prisma vs Drizzle.~~ Prisma. Decided.
- ~~Email provider.~~ Resend. Decided. Sending domain: `streamour.net` with SPF/DKIM records in Cloudflare.
- Should the existing shared password keep working during the transition as a "legacy household login" that maps to the owner account? (Suggested: yes for one release, then removed.)

## Proposed issues

1. Add Postgres + Prisma, schema for users/sessions, migrations on container start, staging DB. *(Chore, L)*
2. Replace shared-password auth with user sessions; keep legacy password → owner for one release. *(Feature, M)*
3. Email sending module with provider adapter and `log` mode; DNS records for the sending domain. *(Chore, S)*
4. Server-side watch progress, recently played and player settings; legacy `localStorage` import. *(Feature, M)*
5. Writable `/cache` volume; HLS route and scanner read from it with legacy fallback. *(Chore, S)*
6. Nightly DB backup cron and restore runbook. *(Chore, S)*
7. Rate limiting for auth and code endpoints. *(Chore, S)*
