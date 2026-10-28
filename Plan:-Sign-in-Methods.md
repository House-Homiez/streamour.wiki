# Plan: Sign-in Methods

Optional ways to sign in beyond email + password, connected by the user from settings. The site never forces anyone to connect Google or a phone; it only requires a verified email (see [[Plan: Accounts and Invites]]). The same code-sending machinery is reused for Switch-with-2FA in [[Plan: Friends and Presence]].

Depends on [[Plan: Foundation]] and the accounts plan.

## Methods

| Method | How | Required? |
|---|---|---|
| Email + password | Baseline | Yes (password optional if another method is connected) |
| Google | OAuth 2.0 / OpenID Connect, `openid email profile` scopes | Optional |
| Phone | SMS one-time code | Optional |

Email verification is mandatory for every account. Connecting Google to an account whose email matches auto-verifies it.

## Data

```
auth_identities  id, user_id, provider (google|phone), provider_subject, email_or_number, created_at
```

One user can have several identities. Removing the last sign-in method is blocked unless a password is set.

## Flows

**Connect Google (from Settings → Sign-in methods):** standard OAuth redirect to Google, callback verifies the ID token, stores `sub` as `provider_subject`. If that Google account is already linked to another user, refuse with a clear message.

**Sign in with Google (from the login page):** same OAuth round-trip; if the `sub` matches an identity, create a session. If not, and no invite token is in the flow, show "no account for this Google login; ask for an invite". Invite acceptance can offer "Continue with Google" so a new account gets created with the Google identity attached.

**Connect phone:** enter number → SMS code → verified → stored. Sign in with phone: enter number → code → session. Numbers stored in E.164.

**Codes:** 6 digits, 10-minute expiry, 5 attempts, rate-limited per destination and per IP. Shared table with email verification (`verification_codes`, `channel` = email or sms).

## Providers and setup (Avinh)

- **Google:** a Google Cloud project, OAuth consent screen (external, test users while unverified), a Web client with redirect URIs for `https://streamour.net/api/auth/google/callback` and the staging URL. Client ID/secret go in the server `.env`.
- **SMS:** Twilio (or similar) account and a sending number; costs per message and needs sender registration in the US (A2P 10DLC) which takes days and has a monthly fee. Credentials in `.env`.

## Open questions

- **Is phone sign-in worth it right now?** It is the most expensive piece here (registration, per-message cost, abuse surface) and email codes cover 2FA. Suggested: build the provider abstraction and Google first; add SMS later if people actually want it.
- Should Google be the only social provider, or design the identities table for others (Apple, Discord)? (The table above already allows it; only Google gets built.)
- Should the login page show Google at all when no account has connected it? (Suggested: yes, it's harmless and lets invitees discover it.)

## Proposed issues

1. `auth_identities` model and Settings → Sign-in methods section (connect / disconnect, guard against lockout). *(Feature, S)*
2. Google OAuth: connect from settings, sign in from login page, "Continue with Google" on invite acceptance. *(Feature, M)*
3. Code service refactor: one module for email and SMS codes with rate limits, used by verification, reset, 2FA. *(Chore, S)*
4. Phone sign-in via SMS provider, behind a feature flag until provider registration is complete. *(Feature, M)*
