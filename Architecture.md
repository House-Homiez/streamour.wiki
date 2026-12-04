# Architecture

One Next.js app in one container, plus a Postgres container beside it (Prisma, `lib/db.ts`, migrations applied on container start). The database holds accounts and sessions (`users`, `sessions`) and each user's watch state (`watch_progress`, `recently_played`, `settings`). The media itself stays on disk, and nothing user-specific is kept in the browser any more.

## Request flow

```
browser ──► middleware.ts ─── no session cookie ──► /login
               │ cookie present (verified later, by the API routes)
               ▼
        page (home / show / watch / updates)
               │
               ├── GET /api/shows            scans MEDIA_DIR → JSON tree of shows
               ├── /api/me/*                 the user's progress, continue-watching, settings
               ├── GET /api/media/<path>     file bytes, or ffmpeg stream for MKV
               │        ?subtitle=auto|<n>   extract embedded track → VTT
               └── GET /api/hls/<path>       HLS playlist + segments (generated into /cache on first play)
```

## Pieces

- **Auth** (`lib/auth.ts`, `app/api/auth/login`, `middleware.ts`): per-user sessions. Signing in creates a row in `sessions` and sets an HttpOnly cookie holding an opaque random token; the database stores only the token's SHA-256 hash. Sessions last 30 days from last use (extended at most once an hour) and signing out deletes the row. `middleware.ts` is only a cheap first gate (cookie present or redirect to `/login`); the real check is `requireSession()`, which every data-returning API route (media included) calls and which answers 401 for unknown, revoked or expired tokens. The pages redirect to `/login` on a 401.
  - For this release the only way to sign in is the shared `AUTH_PASSWORD`, which signs you in as the owner account (created from `OWNER_EMAIL` at the first sign-in). That path is behind `LEGACY_PASSWORD_LOGIN` and goes away once invites exist; see [[Plan: Accounts and Invites]].
  - Two roles, Owner and Member, plus a disabled state (`users.disabled_at`): a disabled account can't sign in and its sessions are revoked, but its progress is kept. Owner-only routes call `requireOwner()`; role changes and disabling go through `lib/users.ts`, which won't demote or disable the last owner or let you disable yourself. The first owner is created from `OWNER_EMAIL` when the server starts (`instrumentation.ts`). If every owner were ever disabled, signing in with the shared password re-enables the `OWNER_EMAIL` account.
  - Sign-in is rate limited (`lib/rate-limit.ts`): 10 wrong passwords per address, or 30 per account, in 10 minutes, then 429 with `Retry-After`. Counters live in memory and reset when the container restarts. New sign-in and code endpoints must use the same module.
  - Accounts come only from invites (`lib/invites.ts`, `/admin`, `/invite/<token>`); people sign in with a username or email and their own scrypt-hashed password. Anything shown to other people goes through `toPublicUser()` (`lib/profile.ts`), which carries no email.
- **Pages** are server components where they show data (`app/page.tsx`, `browse`, `list`, `show/[id]`, `party`): they call `requireViewer()` and `lib/catalog.ts` and send finished HTML inside `AppShell` (the frame: a sidebar that lists every place on wide screens, a tab bar plus "More" sheet on phones, search in the header). Ratings and comments are rendered in the page by `components/Discussion.tsx`. Library images are served resized by `/api/img`. The rules that keep the site fast are in CLAUDE.md.
- **Permissions** (`lib/permissions.ts`): four switches per person on `users` (create watch parties, download new shows, upload shows, configure users). Owners have all of them. Routes behind one start with `requirePermission()`; they are granted on the Users page (`/users`).
- **Downloads** (`lib/downloads.ts`): the Downloads page searches through Prowlarr and starts torrents in qBittorrent, both inside a Mullvad-only container on the server (see [[Home Server]]). The app never writes downloads itself; qBittorrent saves into `Show/Season N/`.
- **Uploads** (`lib/uploads.ts`): the Upload page sends episode files in chunks; this is the only code that writes into the media folder, through a separate writable mount.
- **Activity** (`lib/activity.ts`): `show_activity` records when each person last watched each show; it drives "watching now / watched" on friends' pictures, Recently watched and Popular. My list, recommendations and owner-set categories live there too.
- **Social** (`lib/friends.ts`, `lib/social.ts`, `lib/targets.ts`): friend requests, ratings out of 10 and comments. Ratings and comments attach to a *target key*, the media-relative path of a show, season or episode, and are visible to every member.
- **Watch parties** (`lib/party.ts`, `lib/party-rules.ts`, `lib/party-hub.ts`, `app/party/[id]`): a room with one shared playback clock in Postgres, pushed to browsers over Server-Sent Events. Guests without an account join with a 4-digit code and can only load the room's show (`lib/media-access.ts`). Full description: [[Plan: Watch Parties]].
- **Scanner** (`lib/library.ts`, served by `app/api/shows`): walks `MEDIA_DIR` on each call. Cheap because it's just `readdir`; no caching layer.
- **Media route** (`app/api/media/[...path]`): the interesting one.
  - Non-MKV files: plain static serving with HTTP range support (needed for seeking).
  - MKV: spawns `ffprobe` to get codec + duration, then `ffmpeg` to remux (or transcode when the codec isn't H.264) into fragmented MP4 streamed to the response. Seeking is implemented by restarting ffmpeg at an offset.
  - Subtitles: `ffmpeg` extracts the chosen embedded track and converts to VTT; external `.srt` is converted in-process.
- **HLS route** (`app/api/hls/[...path]`): what the player uses for MKV. `master.m3u8` lists the main stream plus one audio-only rendition (`a<N>/`) per extra audio track, so the player can switch between sub and dub; `/api/tracks/...` tells the player which audio tracks and subtitles an episode has. Looks for a complete playlist in the cache volume (`/cache/hls/<Show>/<Season>/<file>.mkv/`), then for a legacy `<file>.mkv.hls/` folder next to the source, and otherwise runs `ffmpeg` to generate into the cache.
- **Paths** (`lib/media-path.ts`, `lib/cache.ts`): every route turns URL segments into a filesystem path with `resolveMediaPath()`, which refuses anything outside the media folder. `lib/cache.ts` maps a media path to its place in the cache.
- **Player** (`app/watch/page.tsx`, source handling in `lib/hls-client.ts`): native `<video>`, fed by hls.js for MKV (Safari plays HLS natively); auto-plays the next episode; audio-track and subtitle pickers. It asks the server where the user left off, and saves the position every 10 seconds, on pause, and when the player is left.
- **Watch state** (`lib/watch-state.ts`, `app/api/me/*`, browser side in `lib/me-client.ts`): progress, the continue-watching row and player settings (volume, subtitle position and sync) are stored per user, keyed by *episode key*, the media-relative path (`Show/Season 1/01 - Name.mkv`, see `lib/episode-key.ts`). Renaming a file orphans its progress. Saving a position at 95% or more of the duration clears the progress and the show's continue-watching entry.
  - Browsers that used the site before v1.4.0 still hold the old `localStorage` keys. The first page they load posts them to `/api/me/import-legacy` (the furthest position wins, settings only fill gaps) and then deletes them.
- **Updates page** (`app/updates`, `lib/changelog.ts`): static data; the first entry's version is the current site version shown in the header.

## Operational shape

- Built with the multi-stage `Dockerfile` into a `node:22-alpine` runtime with `ffmpeg`; runs as a non-root user; Next standalone output.
- `docker-compose.yml` mounts the media folder read-only, mounts a writable `/cache` volume for generated HLS and thumbnails, and has a healthcheck against `/api/health`.
- Both environments and the deploy mechanics: [[Deploying]].

## Things to know before changing playback

- Every MKV viewer costs one ffmpeg process on the server for the duration of playback. Transcodes are CPU-bound; the box is a laptop.
- `Cache-Control: no-cache` on remuxed streams is deliberate; the output isn't byte-stable between runs.
- The browser only gets `video/mp4` for MKV, so `.mkv` in a URL is a hint for the player (it uses it to decide whether to request embedded subtitles), not a content type.
