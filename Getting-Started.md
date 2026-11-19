# Getting Started

## Prerequisites

- Node.js 20 or newer (the Docker image uses 22)
- `ffmpeg` and `ffprobe` on your PATH
  - Ubuntu/Debian: `sudo apt install ffmpeg`
  - macOS: `brew install ffmpeg`
- Docker with Compose v2, for the local Postgres database and to run the production image locally
- `gh` (GitHub CLI) logged in, for issues, PRs and deploys

## Clone and run

```bash
git clone https://github.com/SlimeyTurtles/streamour.git
cd streamour
npm install
```

Start the database. It is the same Postgres container production uses, listening on `127.0.0.1:5436`:

```bash
cp .env.example .env     # set POSTGRES_PASSWORD to anything
docker compose up -d postgres
```

Create `.env.local`:

```
AUTH_PASSWORD=anything-you-like
OWNER_EMAIL=you@example.com
MEDIA_DIR=/absolute/path/to/your/media
DATABASE_URL=postgresql://streamour:<POSTGRES_PASSWORD>@localhost:5436/streamour
```

`MEDIA_DIR` defaults to `./media` inside the repo if unset. Apply the migrations, then run:

```bash
DATABASE_URL=postgresql://streamour:<POSTGRES_PASSWORD>@localhost:5436/streamour npm run db:deploy
npm run dev      # http://localhost:3000, log in with AUTH_PASSWORD
```

Signing in with `AUTH_PASSWORD` signs you in as the owner account, which is created from `OWNER_EMAIL` the first time. Sessions are rows in the `sessions` table; `npm run db:studio` shows them.

(Prisma's CLI reads `DATABASE_URL` from the shell or `.env`, not from `.env.local`, hence the prefix.)

You'll want at least one show in your media folder. Layout is in [[Media Library]]. A single `.mkv` or `.mp4` in `Some Show/Season 1/` is enough.

## Running the container locally

Same thing production runs:

```bash
cp .env.example .env     # set AUTH_PASSWORD, OWNER_EMAIL, MEDIA_PATH (host path to media) and POSTGRES_PASSWORD
docker compose up -d --build
docker compose logs -f
```

This starts the app and its Postgres container. The app applies pending migrations before it starts listening, so a fresh `up` creates the schema.

## Email in development

Outbound email goes through `sendMail()` in `lib/mail.ts`. With `MAIL_PROVIDER` unset (or `log`), emails are printed to the server log instead of being sent, so codes and invite links can be copied from the terminal. Staging is pinned to `log` too. Only production sets `MAIL_PROVIDER=resend`; see [[Deploying]].

## Changing the database schema

1. Edit `prisma/schema.prisma`.
2. `npm run db:migrate -- --name what_changed` (with `DATABASE_URL` set as above). This writes a new folder under `prisma/migrations/` and applies it locally.
3. Commit the migration with the code that needs it. Never edit a migration that has been applied anywhere.

Deploying the branch to staging applies it to staging's own throwaway database; production gets it when `main` is deployed. See [[Deploying]].

## Commands

| Command | What |
|---|---|
| `npm run dev` | Dev server via `server.js` wrapper (adds timestamps to logs) |
| `npm run build` | Production build. Run before opening a PR. |
| `npm run lint` | ESLint |
| `npm run start` | Serve the production build |
| `npm run db:migrate -- --name x` | Create and apply a migration after a schema change |
| `npm run db:deploy` | Apply pending migrations |
| `npm run db:studio` | Browse the database in a browser |

## Repo map

```
app/
  api/auth/login/      POST login (creates a session), DELETE logout (revokes it)
  api/shows/           GET: scans the media folder → shows/seasons/episodes
  api/health/          GET: public liveness + database check, used by deploy smoke tests
  api/media/[...path]/ GET/HEAD: serves files; remuxes MKV→MP4 on the fly; extracts subs
  api/hls/[...path]/   HLS playlist/segments, generated into the cache on first play
  login/  show/[id]/  watch/  updates/   pages
lib/changelog.ts       versioned changelog that drives /updates
lib/auth.ts            sessions: requireSession() guards API routes; owner bootstrap
lib/db.ts              Prisma client singleton
lib/media-path.ts      resolveMediaPath(): URL segments → a path inside the media folder, or null
lib/cache.ts           where generated HLS and thumbnails live (CACHE_DIR, default ./.cache)
lib/mail.ts            sendMail() over a provider: log (default) or Resend
lib/mail-templates.ts  invite, verify email, one-time code, new sign-in
prisma/                schema.prisma and migrations (applied on container start)
docker-entrypoint.sh   runs `prisma migrate deploy`, then starts the app
middleware.ts          first gate: no session cookie → /login (real check is lib/auth.ts)
tools/                 media prep scripts (thumbnails, subtitles, conversions, HLS)
.github/workflows/     manual deploy workflows (production, staging)
docker-compose*.yml    production, plus staging override
CLAUDE.md              short conventions file read by Claude Code sessions
```
