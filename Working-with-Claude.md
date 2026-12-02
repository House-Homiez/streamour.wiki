# Working with Claude

Most work on this repo is done through Claude Code. This page is for the human driving it; Claude itself reads `CLAUDE.md` in the repo root, which is the short version of this wiki.

## What Claude already knows

`CLAUDE.md` is committed and loaded automatically. It covers the project layout, the changelog/versioning rule, the deploy workflows and where this board and wiki are. If you change a convention, change it in **both** `CLAUDE.md` and the relevant wiki page.

## Permissions

Each developer's Claude Code sessions prompt for shell commands unless they're allowlisted. Two places to put allow rules:

- `.claude/settings.json` (committed, shared): the routine commands everyone runs here: `gh issue/pr/workflow/run/project` read and create commands, `npm run build|lint|dev`, `npm install`, `npx tsc`, `docker compose config`, `ffprobe`. Nothing destructive, no `sudo`, no `git push`, no server access. Propose additions in a PR like any other change.
- `.claude/settings.local.json` (ignored by git): your personal extras.

**Claude always ships to production** (Avinh's standing instruction, Dec 2026): after a PR is verified and merged it runs `gh workflow run "Deploy production" --ref main` without asking, waits for the run, checks the live site and says what it deployed. Staging comes first for anything touching playback, auth or migrations.

## Good prompts for this repo

- Start with the issue: *"Pick up #12 from the board"*. Claude can read it with `gh issue view 12`.
- Ask for the full loop: *"fix, add the changelog entry and bump the version, open a PR that closes #12, deploy the branch to staging"*.
- For anything touching the server, say so explicitly. Claude can SSH to the home server from Avinh's machine only; see [[Home Server]].

## Things Claude should not do without asking

- Delete media or anything on the server.
- Run **Deploy production** on a branch other than `main` (from `main` it needs no asking).
- Change `.env` values on the server.
- Rewrite history on `main`.

## Keeping the agent context small

Don't paste the whole wiki into prompts. `CLAUDE.md` plus the issue is usually enough. When a page here is the right context, link it and let Claude fetch it.
