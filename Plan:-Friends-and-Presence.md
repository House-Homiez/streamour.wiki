# Plan: Friends and Presence

The social layer: add other members as friends, see what they're watching, and let trusted friends watch "as you". This is the most design-heavy area and has the most open questions; please read those before the data model.

Depends on [[Plan: Foundation]] and [[Plan: Accounts and Invites]]. The 2FA tier depends on [[Plan: Sign-in Methods]] for codes.

## User stories

- As a member, I can find other members and send a friend request; they accept or ignore.
- As a member, I can see on the home page which friends are watching right now and what, and what they watched recently.
- As a member, I control per friend what they get: **View** (see my activity), **Impersonate** (watch from my account), or **Impersonate with 2FA** (watch from my account only after entering a code sent to me... or to them, see questions).
- As a member, I can set a global "appear offline" / "hide my activity" toggle.
- As a friend with impersonate access, I can switch into my friend's perspective, watch, and switch back; it's obvious at all times whose perspective I'm in.

## Access levels

| Level | Friend can | Notes |
|---|---|---|
| **None** | Nothing beyond being in your friends list | Default on accept |
| **View** | See you're online, what you're watching now, your recent history | No effect on your account |
| **Impersonate** | Everything in View, plus switch to your perspective: your continue-watching, your progress; their watching advances **your** progress | Audit-logged; you're notified |
| **Impersonate + 2FA** | Same as Impersonate but each switch requires a fresh one-time code | Code goes to the **account owner** (you), who reads it to the friend, or to the friend's own verified email/phone; see questions |

Levels are set per friend, per direction. Alice granting Bob impersonate doesn't grant Bob's account to Alice.

## Data

```
friendships      id, requester_id, addressee_id, status (pending|accepted|blocked), created_at, accepted_at
friend_grants    grantor_id, grantee_id, level (none|view|impersonate|impersonate_2fa), updated_at
presence         user_id, episode_key, position_s, updated_at        (one row per user, upserted every ~15 s while playing)
impersonations   id, grantee_id, grantor_id, started_at, ended_at, verified_with (none|email|sms), ip
```

Presence is a heartbeat from the player. "Watching now" = `updated_at` within the last 60 s. Recent history comes from `recently_played`.

## Impersonation mechanics

- Switching is a server action that mints a **second session scope** on the same cookie: `acting_as = grantor_id`. Every read/write of progress, recently-played and settings uses `acting_as` when present; account-level actions (settings, friends, invites, admin) always use the real user and are **blocked** while acting as someone else.
- A persistent banner shows "Watching as Alice — switch back". Switching back clears `acting_as`.
- Impersonation ends automatically after 12 hours or when the grantor lowers the level.
- The grantor gets an email the first time a friend impersonates them each day, and can see the log in Settings → Privacy.
- For the 2FA tier the switch screen asks for a code. The code is sent to the grantor's verified email (or phone); the grantor relays it or declines. This keeps the grantor in control of each session. The alternative (code to the grantee) only proves the grantee is who they are, which a password already does, so the grantor-side code is the one that adds something.

## Presence and privacy

- Heartbeats only while the player is playing; paused for >5 minutes counts as not watching.
- Global toggle "Hide my activity" stops heartbeats and hides history from everyone regardless of grants.
- Presence is only visible to friends with View or higher; never to non-friends; owners don't get a bypass.

## Home page changes

A "Friends" row: avatars with a live dot and the episode title for anyone watching now; click opens the friend page (what they're watching, recent, and a "Watch as Alice" button if granted). Hidden entirely when the user has no friends with View access.

## Open questions, please answer before issues are cut

1. **What does impersonate actually give?** Everyone already shares the same library. Impersonating as implemented above gives a friend *your progress and continue-watching* and advances *your* progress when they watch. That matches a couple watching a show "together" on separate devices and keeping one position. If the intent was something else (e.g. per-user library restrictions in future, where impersonating unlocks shows), say so; it changes the design.
2. **"Watch things with them"**: does this mean synchronized playback (a watch party where play/pause/seek are shared live), or just the shared-progress model above? Synced playback is a separate, larger feature (WebSocket room, host controls) and would be its own plan page.
3. Who should the 2FA code go to: the grantor (proposed) or the grantee?
4. Should friends be able to find each other by searching all members, or only by exact email/handle? (Small household: full list is fine. If invites go wider: search by exact email.)
5. Should "View" show the exact timestamp in the episode, or just the episode?

## Proposed issues

1. Friend requests: send, accept, ignore, remove, block; friends list in Settings. *(Feature, M)*
2. Per-friend access level UI and `friend_grants`. *(Feature, S)*
3. Presence heartbeat from the player; "watching now" API; Friends row on the home page. *(Feature, M)*
4. Friend profile page: now watching, recent history, honoring the View grant and the hide-activity toggle. *(Feature, S)*
5. Impersonation: `acting_as` session scope, switch/switch-back, banner, blocked account actions, audit log, daily notification email. *(Feature, L)*
6. 2FA-gated impersonation using the code service. *(Feature, S, after Sign-in Methods issue 3)*
7. Privacy settings: hide activity, impersonation log view. *(Feature, S)*
8. *(If wanted)* Synchronized watch party — separate plan page first.
