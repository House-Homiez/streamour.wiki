# Plan: Friends and Presence

Two related features. **Friends and presence**: add other members as friends and see what they're watching. **Account switching**: Netflix-style switching between accounts on a shared device, without signing out and in, gated per account by nothing, or by a one-time code. Switching is not a "watch together" feature; it's a profile switcher whose permissions are set by the account being switched into.

Depends on [[Plan: Foundation]] and [[Plan: Accounts and Invites]]. The 2FA tier depends on [[Plan: Sign-in Methods]] for codes.

## The three scenarios this is designed for

| Scenario | What's wanted | Level |
|---|---|---|
| **Brother**, lives elsewhere | See what each other is watching and have watched. Never uses the other's device. | **View** |
| **Girlfriend's iPad**, signed in as her | Avinh picks it up and wants to be in his account with one tap, no sign-out/sign-in, no code. | **Switch** |
| **Roommates' shared TV**, signed in as a roommate or a household account | Avinh wants one-tap switching into his account, but roommates must not be able to do it when he's not there. | **Switch with 2FA** (code goes to Avinh's phone/email, he types it in) |

In every case the grant is **from the account being switched into** (Avinh) **to the account signed in on the device** (girlfriend, roommate, TV). The grantor stays in control: they set the level, see the log, and can revoke.

## User stories

- As a member, I can find other members and send a friend request; they accept or ignore.
- As a member, I can see on the home page which friends are watching right now and what, and what they watched recently.
- As a member, I control per friend what their signed-in device can do with my account: **View** (see my activity), **Switch** (switch into my account with one tap), or **Switch with 2FA** (switch only after entering a code sent to me).
- As a member on a shared device, I can switch into my own account from the friends row, watch, and it switches back automatically or when I tap "switch back"; it's obvious at all times whose account is active.
- As a member, I can set a global "hide my activity" toggle.
- As a household, we can create a device account ("Living room TV") that stays signed in and that each of us grants Switch-with-2FA to.

## Access levels

| Level | The friend's device can | Notes |
|---|---|---|
| **None** | Nothing beyond being in your friends list | Default on accept |
| **View** | See you're online, what you're watching now, your recent history | No effect on your account |
| **Switch** | Everything in View, plus switch into your account: your continue-watching and progress; watching advances **your** progress | One tap. Audit-logged; you're notified |
| **Switch with 2FA** | Same as Switch, but each switch requires a fresh one-time code sent to **you** (the account owner) | For shared devices where you want to prove it's you at the screen |

Levels are set per friend, per direction. Alice granting Bob's device Switch doesn't let Alice switch into Bob's account.

### Device accounts

A shared TV is best signed in as a plain Member account named for the place ("Living room TV"). It has a long-lived session, no email of its own needed beyond the owner's, and the owner can mark it as a *device* so it cannot change settings, add friends or accept invites. Each roommate then grants it Switch-with-2FA to their own account. This avoids tying the TV to one roommate's identity. Device accounts are optional; a roommate's own account works the same way.

## Data

```
friendships      id, requester_id, addressee_id, status (pending|accepted|blocked), created_at, accepted_at
friend_grants    grantor_id, grantee_id, level (none|view|switch|switch_2fa), auto_revert (manual|episode_end|4h|12h), updated_at
presence         user_id, episode_key, position_s, updated_at        (one row per user, upserted every ~15 s while playing)
account_switches id, device_user_id, into_user_id, started_at, ended_at, end_reason (manual|timeout|revoked), verified_with (none|email|sms), ip
```

Presence is a heartbeat from the player. "Watching now" = `updated_at` within the last 60 s. Recent history comes from `recently_played`.

## Switching UI

Modelled on Netflix's "Who's watching?" screen:

- The avatar menu in the header gets **Switch account**, which opens a picker listing every account that has granted the signed-in device Switch or Switch-with-2FA. 2FA ones show a lock icon. The device's own account is always listed for switching back.
- On a **device account** (see below) the picker is the landing screen after sign-in and after auto-revert, so a TV behaves like a Netflix profile chooser: pick a face, enter a code if locked, watch.
- Switching is also reachable from a friend's profile page, but the picker is the primary path.

## Switching mechanics

- Switching is a server action that adds an **`acting_as`** scope to the device's existing session. Every read/write of progress, recently-played and player settings uses `acting_as` when present. Account-level actions (settings, friends, invites, admin) always use the real signed-in user and are **blocked** while switched.
- A persistent banner shows "Watching as Avinh — switch back". Switching back clears `acting_as`.
- **Auto-revert** protects the account on shared devices. The grantor chooses per grant: when the episode ends, after 4 hours, after 12 hours, or only when switched back manually. Default for Switch-with-2FA is *episode end* (plus 15 minutes idle so auto-play into the next episode still works); default for Switch is *12 hours*.
- The grantor gets an email the first time a device switches into their account each day, and can see the full log in Settings → Privacy, with a "revoke and sign out of my account on that device" action.
- **2FA tier:** the switch screen asks for a 6-digit code. The code is sent to the **account owner's** verified email or phone. Since in the shared-TV scenario the owner is the one standing at the TV, they read it off their phone and type it in. If someone else tries to switch, the owner gets an unexpected code and knows. Codes expire in 10 minutes, 5 attempts, and reuse the code service from [[Plan: Sign-in Methods]].

## Presence and privacy

- Heartbeats only while the player is playing; paused for >5 minutes counts as not watching.
- Global toggle "Hide my activity" stops heartbeats and hides history from everyone regardless of grants.
- Presence is only visible to friends with View or higher; never to non-friends; owners don't get a bypass.

## Home page changes

A "Friends" row: avatars with a live dot and the episode title for anyone watching now; click opens the friend page (what they're watching, recent, and a "Switch to Alice" button if that device has been granted Switch). Hidden entirely when the user has no friends with View access.

## Open questions

Resolved:

- ~~What does switching grant?~~ Watching with the switched-into account's progress and continue-watching, advancing it. Confirmed by the three scenarios above.
- ~~Who gets the 2FA code?~~ The account owner. Confirmed.
- ~~Is "watch together" synchronized playback?~~ No. Switching is Netflix-style account switching; no live co-watching feature is planned.
- ~~Device accounts first pass or later?~~ First pass.

Still open (small, can be settled during implementation):

1. Should friends be able to find each other by searching all members, or only by exact email/handle? (Small household: full list is fine.)
2. Should "View" show the exact timestamp in the episode, or just the episode?

## Proposed issues

1. Friend requests: send, accept, ignore, remove, block; friends list in Settings. *(Feature, M)*
2. Per-friend access level UI and `friend_grants` with auto-revert setting. *(Feature, S)*
3. Presence heartbeat from the player; "watching now" API; Friends row on the home page. *(Feature, M)*
4. Friend profile page: now watching, recent history, honoring the View grant and the hide-activity toggle. *(Feature, S)*
5. Account switching: `acting_as` session scope, account picker in the avatar menu, switch/switch-back, banner, auto-revert, blocked account actions, audit log, daily notification email. *(Feature, L)*
6. Device accounts: *device* flag on a Member, restricted actions, long-lived session, picker as landing screen. *(Feature, S)*
7. Switch-with-2FA using the code service, code to the account owner. *(Feature, S, after Sign-in Methods issue 3)*
8. Privacy settings: hide activity, switch log with remote revoke. *(Feature, S)*
