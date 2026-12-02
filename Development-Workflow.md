# Development Workflow

Two people plus Claude Code sessions work on this repo. The workflow is light but every step exists for a reason.

## 1. Start from an issue

Every change begins as an issue on the [board](https://github.com/users/SlimeyTurtles/projects/11). Found a bug while doing something else? Open an issue and keep going. Set:

- **Work type:** Bug / Feature / Chore
- **Priority:** P0 (broken for users, fix now) / P1 (next) / P2 (someday)
- **Status:** Backlog, or Ready if it's agreed and unblocked

Move it to **In progress** when you pick it up.

## 2. Branch

Branch from `main`. Name it after the issue, e.g. `fix/12-mp4-episodes` or `feat/15-staging-hostname`. Push early; a branch on GitHub can be deployed to staging at any time (see [[Deploying]]).

## 3. Make the change

Before opening a PR:

- `npm run build` passes (type errors fail the production image build, so catch them here).
- `npm run lint` passes.
- `npm test` passes (Vitest; put rules that can be tested without a database in pure functions and test those).
- **If the change is user-facing**, do the changelog and version bump (next section). Internal-only work (refactors, tooling, docs, CI) skips this.

## 4. Changelog and versioning

The site has an `/updates` page driven by `lib/changelog.ts`. For any user-facing change:

1. Add a new entry at the **top** of the `changelog` array: bumped `version`, today's date (`YYYY-MM-DD`), a short title, and changes grouped as `added` / `changed` / `fixed`.
2. Set `version` in `package.json` to the same value.

Version bump rules:

| Change | Bump | Example |
|---|---|---|
| Bug fix | patch | 1.2.0 → 1.2.1 |
| New feature | minor | 1.2.0 → 1.3.0 |
| Major overhaul | major | 1.2.0 → 2.0.0 |

If several PRs land before a release, each one adds its own entry; don't batch.

## 5. Pull request

Open a PR against `main`. Mention the issue in the description (`Closes #12`) so the board moves it to **In review** and then **Done** when merged. Small PRs are fine and preferred. Ask for a review when the change touches playback, auth, or the deploy workflows; otherwise self-merge is OK.

Deploy your branch to **staging** if the change is visual or touches playback, and put the staging link in the PR.

## 6. Merge and release

Merging to `main` does **not** deploy by itself, so the step is explicit: once the PR is merged, run **Deploy production** (see [[Deploying]]). Claude sessions do this every time without asking ([[Working with Claude]]). Check the `/updates` page shows the new version afterwards.

## Conventions

- TypeScript strict; no `any` without a comment saying why.
- Tailwind for styling; no new CSS files.
- Keep API routes self-contained under `app/api/`. Shared code goes in `lib/`.
- Don't commit `.env*`, anything under `media/`, or build output.
- Commit messages: imperative subject line, body explains *why*.
