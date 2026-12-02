# Plan: Watch Parties

Several people watch the same episode at the same moment, each on their own device, with a chat next to the video. Built in December 2026 (issues #65-#68, PR #70); this page describes it as built.

This is separate from account switching ([[Plan: Friends and Switching]]), which is about one shared screen. A watch party is many screens.

## What people can do

- **Start a party** from an episode: *Watch together* in the player, or *Party* on an episode card. You become the host and land in the room at `/party/<id>`.
- **Invite**: share the room link. People with an account open it and are in. People without an account also need the room's **4-digit code** (generated with the room, shown to everyone inside) and type a name; they join as a guest.
- **Watch in sync**: play, pause or seek on any device does it on all of them. Someone who arrives late lands where the room is.
- **Chat** in the room, and see who is there now.
- **Audio and subtitles**: each person picks their own audio track (original, dub, anything in the file) and subtitles. The host can turn on *Same audio and subtitles for everyone*, which fixes both to the host's choice and disables everyone else's pickers.
- **Run the room** (host and room admins): change the episode (within the same show), make someone a room admin or take it back, remove someone, lock the tracks. Only the host can end the party. Nobody can act on the host.
- When an episode ends, the room loads the next one, paused, and anyone presses play.

## Roles in a room

| Role | Can |
|---|---|
| **Host** | Everything, including ending the party. The account that started it. |
| **Room admin** | Everything the host can, except ending the party or acting on the host. Anyone in the room can be made one, guests included. |
| **Member / Guest** | Play, pause, seek, chat, pick their own tracks (unless locked), leave. |

Room roles are separate from site roles: a site Member can host, and a site Owner has no special powers in someone else's room.

## How sync works

The room has one clock: `(paused, position_s, state_at)` in the `parties` row. A playing room's position is `position_s + (now - state_at)`. Browsers get the row plus the server's time, so each one can compute where the room is on its own clock.

- A browser's play/pause/seek is sent to the server, which restamps the clock and pushes the new state to everyone.
- Players compare themselves with the room every second while playing. Up to 0.35s off: nothing. Up to 3s: play 7-15% faster or slower until caught up. Beyond: jump.
- The player tells the viewer's actions from its own corrections by comparing with the room state, not with flags: a `pause` event while the room is already paused, or a `seeked` that lands on the room's position, was the player following the room.
- Changing the episode sets the clock to paused at 0, so players have time to load it (a first-time HLS conversion can take a while).

## Live updates

`GET /api/party/<id>/events` is a Server-Sent Events stream: `state` (the whole room on every change), `chat`, `ping` (every 10s, carries the server clock), `removed`, `closed`. Connections are held by an in-memory hub (`lib/party-hub.ts`); the app is one process ([[Decisions]] #15), and the state itself is in Postgres, so a restart only drops connections, which reconnect on their own.

If the stream goes quiet for 25s (a proxy buffering it, a dropped connection), the page polls `GET /api/party/<id>?poll=1` every few seconds until events arrive again.

## Guests and what they can reach

A guest has a `party_guest` cookie (random token, hash stored on their `party_members` row) and **no session**. `middleware.ts` lets `/party/*` and `/api/party/*` through for everyone, and lets a request with the guest cookie reach the media routes; the routes then decide:

- Party routes call `requirePartyMember()` / `requirePartyManager()`.
- Media routes (`/api/media`, `/api/hls`, `/api/tracks`) call `requireMediaAccess()`: a member passes; a guest passes only if the resolved path is inside the folder of the show their room is playing. The library, accounts, ratings and comments stay closed to guests.
- The 4-digit code is a second factor on top of an unguessable link, not the only lock: wrong codes are limited to 8 per address per 10 minutes and 30 per room per hour.
- Removing a guest changes the room code, since a guest has no account to ban. Removed accounts cannot rejoin.
- A room ends when the host ends it, or after 24 hours without activity. Guests lose access with it.

## Audio tracks

MKV episodes play through HLS. `/api/hls/<video>/master.m3u8` lists the main stream (video plus the file's first audio track, exactly the HLS that was always generated) and, for every further audio track, an audio-only rendition at `a<N>/playlist.m3u8`, generated on first use into the cache volume. hls.js (or Safari natively) switches between them without reloading the video. MP4 files play directly with their default audio.

Subtitles are the file next to the video (if any) plus every text subtitle track in the MKV; picture-based tracks (PGS, VobSub) are not offered.

## Data

```
parties         id (the link slug), host_id, code, episode_key, paused, position_s, state_at,
                lock_tracks, audio_track, subtitle_track, created_at, last_active_at, closed_at
party_members   id, party_id, user_id (null for a guest), guest_name, guest_token_hash,
                role (HOST|ADMIN|MEMBER), joined_at, removed_at
party_messages  id, party_id, member_id (null = system line), body, created_at
```

## Not done / ideas

- Not tested on Safari/iOS (native HLS with `audioTracks`).
- A "ready check" so the next episode can start by itself once everyone has it loaded.
- Inviting friends from inside the room (today you paste the link).
- Reactions in chat; a host-only-controls mode for big rooms.
