# Deploying

Both environments run on a self-hosted home server as Docker containers. Deploys are **manual GitHub Actions**; pushing to `main` does nothing on its own. The runner lives on the server itself, so the workflows need no secrets: they rsync the checkout into the deploy directory and run `docker compose up -d --build`.

Workflows live in `.github/workflows/`.

## Deploy production

Rebuilds and restarts https://streamour.net from the branch you pick.

- Actions tab → **Deploy production** → *Run workflow* → choose the branch (normally `main`).
- Or: `gh workflow run "Deploy production" --ref main` then `gh run watch`.

Steps: checkout → rsync into `~/streamour` (preserving the server-only `.env`) → `docker compose -p streamour up -d --build` → smoke test on the app port (expects 200 or 307). A failed smoke test fails the run; the previous image is still on disk, so re-run with the last good ref to roll back.

Typical run: about a minute when the build cache is warm, several minutes after dependency changes.

## Deploy staging

Brings up a throwaway copy of any branch next to production, on a separate port, and tears it down automatically.

- Actions tab → **Deploy staging** → *Run workflow* → choose the branch, set `ttl_hours` (default 4).
- Or: `gh workflow run "Deploy staging" --ref my-branch -f ttl_hours=4`.

How it works:

- Separate deploy dir (`~/streamour-staging`), compose project `streamour-staging`, container `streamour-staging`, its own port (see the README for the LAN address). It never touches production.
- Staging reuses production's `.env` on first deploy. For staging-specific values, edit `~/streamour-staging/.env` on the server; it is preserved across deploys.
- A `streamour-staging-reaper` container sleeps for `ttl_hours` and then removes the staging container and image. Re-running the workflow replaces the reaper, so the clock restarts from the latest deploy.
- Staging is LAN-only for now. Giving it a public hostname is tracked on the board.

## Rollback

Run **Deploy production** with the last known-good ref (a tag, a commit SHA, or `main` before the bad merge). There's no separate rollback mechanism; a deploy of an older ref *is* the rollback.

## When a deploy fails

| Symptom | Likely cause | Fix |
|---|---|---|
| Job sits **queued** with an idle, online runner | Runner needs a self-update GitHub couldn't apply (happens when the disk was full) | See [[Home Server]] |
| Build fails with *no space left on device* | Root disk full; Docker build cache grows a few GB per week | `docker builder prune -f --keep-storage 4GB` on the server (a weekly cron does this too) |
| Smoke test gets a non-200/307 | Container crashed on start | `docker compose -p streamour logs --tail 50` on the server |
| Build fails on type errors | `npm run build` wasn't run locally | Fix, push, re-run |
