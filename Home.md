# Streamour

A personal, self-hosted media streaming service: a Netflix-style web app over a folder of shows. Next.js 16 (App Router), React 19, Tailwind 4, TypeScript, ffmpeg for on-the-fly remuxing. Runs as a single Docker container.

**Production:** https://streamour.net
**Board:** https://github.com/users/SlimeyTurtles/projects/11
**Repo:** https://github.com/SlimeyTurtles/streamour

## Start here

| Page | Read it when |
|---|---|
| [[Getting Started]] | You're setting up a dev environment for the first time |
| [[Development Workflow]] | Before your first change: branches, issues, PRs, changelog, versioning |
| [[Deploying]] | You want a branch on staging or a release on production |
| [[Media Library]] | You're adding shows or touching the scanner / player |
| [[Architecture]] | You need to know how a request becomes video on screen |
| [[Working with Claude]] | You use Claude Code on this repo (most of us do) |
| [[Home Server]] | Something on the box itself needs attention |
| [[Roadmap]] | You want to know what's planned and in what order (accounts, friends, media tools, redesign) |
| [[Decisions]] | Before re-opening a technical choice |

## Ground rules

1. **Every change is an issue on the board** first, even small ones.
2. **User-facing changes get a changelog entry and a version bump** before they merge. See [[Development Workflow]].
3. **Nothing deploys automatically.** Pushing to `main` does not deploy. Deploys are manual GitHub Actions. See [[Deploying]].
4. **Secrets live only on the server.** `.env` is never committed.
