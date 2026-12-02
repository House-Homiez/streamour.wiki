# Plan: Friends and Switching

Two related features. **Friends**: add other members as friends and see what they thought of shows, through likes and comments. **Account switching**: Netflix-style switching between accounts on a shared device, without signing out and in, gated per account by nothing or by a one-time code. Switching is not a "watch together" feature; it's a profile switcher whose permissions are set by the account being switched into.

Live presence ("Alice is watching S2E4 right now") is **deferred**. It was the original idea but it's a privacy-sensitive always-on signal and the household doesn't need it yet. Reactions and comments give friends something to look at that each person chose to share. See [[Decisions]] #14.

> **As built (Dec 2026, PR #69):** friends, ratings and comments shipped differently from the design below. Ratings are **1-10 on shows, seasons and episodes** instead of like/dislike, and ratings and comments are visible to **every member**, with friends' ratings shown by name ([[Decisions]] #22). There is no spoiler guard yet. Access levels, account switching, device accounts and privacy settings below are still only a plan. Watching together is its own feature: [[Plan: Watch Parties]].

Depends on [[Plan: Foundation]] and [[Plan: Accounts and Invites]]. The 2FA tier depends on [[Plan: Sign-in Methods]] for codes.

## The three scenarios this is designed for

| Scenario | What's wanted | Level |
|---|---|---|
| **Brother**, lives elsewhere | See what each other liked and said about shows. Never uses the other's device. | **View** |
| **Girlfriend's iPad**, signed in as her | Avinh picks it up and wants to be in his account with one tap, no sign-out/sign-in, no code. | **Switch** |
| **Roommates' shared TV**, signed in as a device account | Avinh wants one-tap switching into his account, but roommates must not be able to do it when he's not there. | **Switch with 2FA** (code to Avinh's phone/email or authenticator app, he types it in) |

In every case the grant is **from the account being switched into** (Avinh) **to the account signed in on the device** (girlfriend, roommate, TV). The grantor stays in control: they set the level, see the log, and can revoke.

## User stories

- As a member, I can find other members and send a friend request; they accept or ignore.
- As a member, I can mark a show liked or not liked, and leave comments on a show or an episode.
- As a member, I can see on a show's page which friends liked it and what they wrote, with spoilers hidden until I've reached that point.
- As a member, I control per friend what their signed-in device can do with my account: **View** (see my reactions and comments), **Switch** (switch into my account with one tap), or **Switch with 2FA** (switch only after entering a code).
- As a member on a shared device, I can switch into my own account from the account picker, watch, and it switches back automatically or when I tap "switch back"; it's obvious at all times whose account is active.
- As a household, we can create a device account ("Living room TV") that stays signed in and that each of us grants Switch-with-2FA to.
- As a member, I can hide my reactions and comments from everyone with one toggle.

## Access levels

| Level | The friend's device can | Notes |
|---|---|---|
| **None** | Nothing beyond being in your friends list | Default on accept |
| **View** | See your likes/dislikes and your comments | No effect on your account |
| **Switch** | Everything in View, plus switch into your account: your continue-watching and progress; watching advances **your** progress | One tap. Audit-logged; you're notified |
| **Switch with 2FA** | Same as Switch, but each switch requires a fresh one-time code sent to **you** (the account owner), or from your authenticator app | For shared devices where you want to prove it's you at the screen |

Levels are set per friend, per direction. Alice granting Bob's device Switch doesn't let Alice switch into Bob's account.

### Device accounts

A shared TV is signed in as a plain Member account named for the place ("Living room TV") with a *device* flag: long-lived session, cannot change settings, add friends, comment or accept invites. Each roommate grants it Switch-with-2FA to their own account. After sign-in and after every auto-revert the device account lands on the account picker, so the TV behaves like a Netflix profile chooser.

## Reactions and comments

```
show_reactions   user_id, show_id, reaction (like|dislike), updated_at           (one per user per show; removing = delete row)
comments         id, user_id, show_id, episode_key (nullable), body, created_at, edited_at, deleted_at
```

- **Reactions** are per show: thumbs up or down, togglable. The show page shows friend avatars under "Friends who liked this" and a count of dislikes without names, unless the viewer taps through.
- **Comments** attach to a show (general) or an episode. Plain text, a few hundred characters, editable by the author, soft-deleted by author or any owner.
- **Spoiler guard**: an episode comment is collapsed behind "Show comment (S2E4)" if the viewer's own progress hasn't reached that episode. Show-level comments are always visible; the composer reminds people to keep them spoiler-free.
- Visible to friends with **View** or higher, and to the author. Never to non-friends. Owners get no bypass except the delete action.
- "Hide my reactions and comments" (Settings → Privacy) hides everything of yours from everyone regardless of grants, without deleting it.

## Switching UI

Modelled on Netflix's "Who's watching?" screen:

- The avatar menu in the header gets **Switch account**, which opens a picker listing every account that has granted the signed-in device Switch or Switch-with-2FA. 2FA ones show a lock icon. The device's own account is always listed for switching back.
- On a device account the picker is the landing screen after sign-in and after auto-revert.
- Switching is also reachable from a friend's profile page, but the picker is the primary path.

## Switching mechanics

- Switching is a server action that adds an **`acting_as`** scope to the device's existing session. Every read/write of progress, recently-played and player settings uses `acting_as` when present. Account-level actions (settings, friends, invites, comments, admin) always use the real signed-in user and are **blocked** while switched.
- A persistent banner shows "Watching as Avinh — switch back". Switching back clears `acting_as`.
- **Auto-revert** protects the account on shared devices. The grantor chooses per grant: when the episode ends, after 4 hours, after 12 hours, or only when switched back manually. Default for Switch-with-2FA is *episode end* (plus 15 minutes idle so auto-play into the next episode still works); default for Switch is *12 hours*.
- The grantor gets an email the first time a device switches into their account each day, and can see the full log in Settings → Privacy, with a "revoke and sign out of my account on that device" action.
- **2FA tier:** the switch screen asks for a 6-digit code: either from the owner's authenticator app (TOTP, see [[Plan: Sign-in Methods]]) or emailed to the owner. Since in the shared-TV scenario the owner is the one standing at the TV, they read it off their phone and type it in. If someone else tries to switch, the owner gets an unexpected email and knows. Codes expire in 10 minutes, 5 attempts.

## Data

```
friendships      id, requester_id, addressee_id, status (pending|accepted|blocked), created_at, accepted_at
friend_grants    grantor_id, grantee_id, level (none|view|switch|switch_2fa), auto_revert (manual|episode_end|4h|12h), updated_at
account_switches id, device_user_id, into_user_id, started_at, ended_at, end_reason (manual|timeout|revoked), verified_with (none|email|totp), ip
show_reactions   see above
comments         see above
```

## Friend profile page

Avatar, display name, their liked shows as a poster row, their recent comments. No live activity. "Switch to Alice" button if that device has been granted Switch.

## Open questions

Resolved: what switching grants (progress + continue-watching), who gets the 2FA code (the owner), watch-together (no), device accounts (first pass), live presence (deferred in favour of reactions and comments).

Deferred until implementation: how friends find each other (full member list is fine for a household), comment length limit, whether dislikes show names.

## Proposed issues

1. #23 Friend requests: send, accept, decline, cancel, remove; `/friends` page. **Done** (PR #69; no blocking).
2. #24 Per-friend access level UI and `friend_grants` with auto-revert setting. *(Feature, S)*
3. #25 Ratings out of 10 on shows, seasons and episodes, friends' ratings by name. **Done** (PR #69).
4. #26 Comments on shows, seasons and episodes with edit, soft delete, owner moderation. **Done** (PR #69; no spoiler guard).
5. #27 Profile page (`/u/<username>`): ratings and recent comments. **Done** (PR #69).
6. #28 Account switching: `acting_as` session scope, account picker in the avatar menu, switch/switch-back, banner, auto-revert, blocked account actions, audit log, daily notification email. *(Feature, L)*
7. Device accounts: *device* flag on a Member, restricted actions, long-lived session, picker as landing screen. *(Feature, S)*
8. Switch-with-2FA using TOTP or an emailed code to the account owner. *(Feature, S, after Sign-in Methods issues 1 and 4)*
9. Privacy settings: hide my reactions and comments, switch log with remote revoke. *(Feature, S)*
