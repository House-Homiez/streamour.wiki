# Working with Claude

Most work on this repo is done through Claude Code. This page is for the human driving it; Claude itself reads `CLAUDE.md` in the repo root, which is the short version of this wiki.

## What Claude already knows

`CLAUDE.md` is committed and loaded automatically. It covers the project layout, the changelog/versioning rule, the deploy workflows and where this board and wiki are. If you change a convention, change it in **both** `CLAUDE.md` and the relevant wiki page.

## Permissions

`.claude/settings.json` is committed and allowlists the routine commands (`gh issue/pr/workflow/run`, `npm run build/lint`, `docker compose config`, `ffprobe`) so sessions don't prompt for them. Add personal extras to `.claude/settings.local.json`, which is ignored by git.

Deploys are deliberately **not** in the committed allowlist beyond `gh workflow run`: Claude can trigger a deploy, but it should say so and you should see it happen.

## Good prompts for this repo

- Start with the issue: *"Pick up #12 from the board"*. Claude can read it with `gh issue view 12`.
- Ask for the full loop: *"fix, add the changelog entry and bump the version, open a PR that closes #12, deploy the branch to staging"*.
- For anything touching the server, say so explicitly. Claude can SSH to the home server from Avinh's machine only; see [[Home Server]].

## Things Claude should not do without asking

- Delete media or anything on the server.
- Run **Deploy production** on a branch other than `main`.
- Change `.env` values on the server.
- Rewrite history on `main`.

## Keeping the agent context small

Don't paste the whole wiki into prompts. `CLAUDE.md` plus the issue is usually enough. When a page here is the right context, link it and let Claude fetch it.
