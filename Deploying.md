# Deploying

Both environments run on a self-hosted home server as Docker containers. Deploys are **manual GitHub Actions**; pushing to `main` does nothing on its own. The runner lives on the server itself, so the workflows need no secrets: they rsync the checkout into the deploy directory and run `docker compose up -d --build`.

Workflows live in `.github/workflows/`.

## Deploy production

Rebuilds and restarts https://streamour.net from the branch you pick.

- Actions tab → **Deploy production** → *Run workflow* → choose the branch (normally `main`).
- Or: `gh workflow run "Deploy production" --ref main` then `gh run watch`.

Steps: checkout → rsync into `~/streamour` (preserving the server-only `.env`) → make sure `.env` has a `POSTGRES_PASSWORD` (generated once if missing) → `docker compose -p streamour up -d --build` → smoke test: poll `/api/health` until it returns 200, which means the app is up **and** can reach its database. A failed smoke test fails the run; the previous image is still on disk, so re-run with the last good ref to roll back.

Typical run: about a minute when the build cache is warm, several minutes after dependency changes.

## Deploy staging

Brings up a throwaway copy of any branch next to production, on a separate port, and tears it down automatically.

- Actions tab → **Deploy staging** → *Run workflow* → choose the branch, set `ttl_hours` (default 4).
- Or: `gh workflow run "Deploy staging" --ref my-branch -f ttl_hours=4`.

How it works:

- Separate deploy dir (`~/streamour-staging`), compose project `streamour-staging`, containers `streamour-staging` and `streamour-staging-postgres`, its own ports (see the README for the LAN address). It never touches production.
- Staging has its **own database**, empty on first deploy. It is not a copy of production.
- Staging reuses production's `.env` on first deploy. For staging-specific values, edit `~/streamour-staging/.env` on the server; it is preserved across deploys.
- A `streamour-staging-reaper` container sleeps for `ttl_hours` and then removes the whole staging project: both containers, the staging database volume and the image. Re-running the workflow replaces the reaper, so the clock restarts from the latest deploy.
- Staging is LAN-only for now. Giving it a public hostname is tracked on the board.

## Database and migrations

Each environment is two containers: the app and a Postgres 16 container (`streamour-postgres`, `streamour-staging-postgres`), with data in a named Docker volume per compose project. The database is only reachable from the app container and from `127.0.0.1` on the server.

Migrations live in `prisma/migrations/`. The container's entrypoint runs `prisma migrate deploy` before Next starts, so:

- A deploy of a branch with a new migration is self-contained; there is no separate migrate step.
- If a migration fails, the container exits instead of serving with a half-migrated schema, the smoke test fails, and the logs show the Prisma error.
- Staging applies a branch's migrations to staging's database only. Production's schema changes when that code is deployed to production.

To look at a database on the server: `docker exec -it streamour-postgres psql -U streamour streamour`.

## Sign-in settings

The server's `.env` needs `OWNER_EMAIL`: the first sign-in creates the owner account from it, and the production workflow refuses to deploy without it. After a deploy that introduces sessions, everyone is asked to sign in once more (the old cookie is no longer accepted).

- `AUTH_PASSWORD` still signs in, as the owner, while `LEGACY_PASSWORD_LOGIN` is not `false`.
- Staging sets `COOKIE_INSECURE=true` itself because it is served over plain HTTP; never set that in production.
- To sign everyone out: `docker exec streamour-postgres psql -U streamour streamour -c 'delete from sessions'`.

## Cache volume

Generated HLS and thumbnails are written to `/cache` in the container, never into the read-only media mount. HLS output is roughly as large as the source video, so where `/cache` lives matters:

- **Production** must set `CACHE_PATH` in the server's `.env` to a directory on the big disk that uid 1001 (the container user) can write to. The production workflow checks this before building and fails with a clear message if it is unset, missing or not writable. One-time setup on the server:
  ```
  sudo mkdir -p <dir on the RAID> && sudo chown 1001:1001 <that dir>
  echo 'CACHE_PATH=<that dir>' >> ~/streamour/.env
  ```
- **Staging** ignores `CACHE_PATH` and uses its own named volume, removed at teardown.
- Without `CACHE_PATH` (local use), compose falls back to a named Docker volume.

Legacy `<file>.mkv.hls/` folders next to sources keep working as a fallback. The cache can be emptied at any time; HLS regenerates on the next play.

## Email

Production sends through Resend when the server's `.env` has:

```
MAIL_PROVIDER=resend
RESEND_API_KEY=<key from the Resend dashboard>
MAIL_FROM=Streamour <no-reply@streamour.net>
APP_URL=https://streamour.net
```

`streamour.net` must be a verified domain in Resend, which means adding the SPF and DKIM records Resend shows for it to the domain's DNS (Avinh). Until those four values are set, production stays in `log` mode: emails are written to the container log, not sent. Staging is always `log`, even though it starts from a copy of production's `.env`; read staging's emails with `docker logs streamour-staging`.

## Rollback

Run **Deploy production** with the last known-good ref (a tag, a commit SHA, or `main` before the bad merge). There's no separate rollback mechanism; a deploy of an older ref *is* the rollback.

**Migrations are not rolled back** by deploying an older ref. If the bad deploy included a migration, the old code runs against the new schema; that is fine for additive changes (new tables or nullable columns) and not for destructive ones. Write destructive migrations as two releases (stop using, then drop).

## When a deploy fails

| Symptom | Likely cause | Fix |
|---|---|---|
| Job sits **queued** with an idle, online runner | Runner needs a self-update GitHub couldn't apply (happens when the disk was full) | See [[Home Server]] |
| Build fails with *no space left on device* | Root disk full; Docker build cache grows a few GB per week | `docker builder prune -f --keep-storage 4GB` on the server (a weekly cron does this too) |
| Smoke test never gets a 200 | Container crashed on start, a migration failed, or the database is down | The job prints the app's last 50 log lines; on the server, `docker compose -p streamour ps` and `docker compose -p streamour logs --tail 50` |
| *CACHE_PATH is not set / does not exist / is not writable by uid 1001* | Production's cache directory isn't set up | See **Cache volume** above |
| Compose stops with *POSTGRES_PASSWORD is required* | `.env` on the server lacks it and compose was run by hand | Run the deploy workflow (it generates one), or add the line yourself |
| Build fails on type errors | `npm run build` wasn't run locally | Fix, push, re-run |
