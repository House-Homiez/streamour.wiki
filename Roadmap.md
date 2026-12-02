# Roadmap

This is the plan for taking Streamour from a single-password household app to a small multi-user service. Each area has its own page with goals, design, open questions and an issue breakdown; the issues are on the [board](https://github.com/users/SlimeyTurtles/projects/11), grouped by milestone.

**Status, December 2026:** Foundation is done. Accounts & Invites is live except forgot-password (#16) and removing the household password (#17). From Friends & Switching, friends, ratings, comments and profiles are live; account switching is not started. Watch Parties is live. The redesign shipped as v2.0.0 with friends' activity, My list, recommendations and categories; what is left of it is listed on its plan page.

| Area | Page | Summary |
|---|---|---|
| 0 | [[Plan: Foundation]] | Database, real sessions, email sending, server-side watch progress, a writable cache volume. Everything else depends on this. |
| 1 | [[Plan: Accounts and Invites]] | Multiple users with roles. Nobody can self-register; an owner issues an invite (link or email) that expires. Email must be verified. |
| 2 | [[Plan: Sign-in Methods]] | In order: email, then Google OAuth 2.0, then phone (deferred, paid). Authenticator-app codes as the free second factor. |
| 3 | [[Plan: Friends and Switching]] | Add friends; rate out of 10 and comment on shows, seasons and episodes. Netflix-style account switching on shared devices: View / Switch / Switch with 2FA, plus device accounts. |
| 3b | [[Plan: Watch Parties]] | Watch an episode together in sync, with chat, guests by room code, room admins, and per-person or host-fixed audio and subtitles. **Built.** |
| 4 | [[Plan: Owner Media Tools]] | Generate thumbnails and process MKV → HLS from the website, with a job queue and progress. |
| 5 | [[Plan: Redesign]] | New visual design and component system, applied to existing pages and used by every new page. |

## Suggested order

```
Foundation ──► Accounts & Invites ──► Owner Media Tools
                      │
                      ├──► Friends & Switching ──► Switch with 2FA       
                      │                                   ▲
                      └──► Sign-in Methods ───────────────┘ (email/phone codes)

Redesign: design system first (alongside Foundation), then pages as they are touched.
```

Why this order:

- **Foundation first** because accounts, friends, presence, media jobs and server-side progress all need a database and real sessions. Doing it once avoids three partial solutions.
- **Accounts before Media Tools** because the tools are owner-only, and "owner" doesn't exist until roles do.
- **Friends before Switch-with-2FA** because the access model needs to exist before gating part of it.
- **Design system early** so the new pages (settings, invites, friends, admin) are built once in the new look instead of built and then restyled.

## Decisions to make before building

Collected on [[Decisions]]. All settled as of 2026-10-28.

## What stays the same

- Media on disk is still the source of truth. No uploads through the app.
- One Docker container per environment, built on the server, deployed by the manual workflows.
- The changelog / versioning rule applies to every user-facing step of this roadmap.
