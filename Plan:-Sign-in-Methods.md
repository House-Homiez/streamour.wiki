# Plan: Sign-in Methods

Optional ways to sign in beyond email + password, connected by the user from settings. The site never forces anyone to connect Google or a phone; it only requires a verified email (see [[Plan: Accounts and Invites]]). The same code-sending machinery is reused for Switch-with-2FA in [[Plan: Friends and Presence]].

Depends on [[Plan: Foundation]] and the accounts plan.

## Methods

| Method | How | Required? |
|---|---|---|
| Email + password | Baseline | Yes (password optional if another method is connected) |
| Google | OAuth 2.0 / OpenID Connect, `openid email profile` scopes | Optional |
| Phone | SMS one-time code | Optional, deferred (cost) |
| Authenticator app (TOTP) | 6-digit code from Google Authenticator / 1Password etc. | Optional second factor, free |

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

## Order of work

1. **Email** (verification, password reset, codes) — part of Accounts and Invites and the code service.
2. **Google OAuth 2.0** — connect from settings, sign in from the login page.
3. **Phone** — last, once a provider is chosen, see cost below.

## On "free" SMS APIs

There aren't any suitable for production. Every provider that reliably delivers to US carriers charges per message and requires sender registration:

| Provider | Per SMS (US) | Monthly | Registration |
|---|---|---|---|
| Twilio | ~$0.0083 | ~$1.15 for the number | 10DLC campaign: one-time fee plus ~$2–10/month, approval takes days |
| Telnyx / Vonage / AWS SNS | similar | similar | similar |

Free tiers are trial credits with "verified recipients only" restrictions, which defeats the purpose. Email-to-SMS carrier gateways are free but unreliable and being shut down.

**Suggested alternative for the 2FA need:** support **authenticator apps (TOTP)** and/or **passkeys** as a second factor. Both are free, work offline, and are what the roommates'-TV scenario really needs (prove it's Avinh at the screen). Phone *sign-in* can still come later if someone actually wants it. This is recorded as a proposed decision on [[Decisions]].

## Open questions

- TOTP, passkeys, or both as the free second factor? (Suggested: TOTP first; it's a few dozen lines with a standard library and every phone has an authenticator app.)
- Should Google be the only social provider? (The identities table allows others; only Google gets built.)

## Proposed issues

1. Code service: one module for email (and later SMS/TOTP) codes with rate limits, used by verification, reset and Switch-with-2FA. *(Chore, S)*
2. `auth_identities` model and Settings → Sign-in methods section (connect / disconnect, guard against lockout). *(Feature, S)*
3. Google OAuth 2.0: connect from settings, sign in from login page, "Continue with Google" on invite acceptance. *(Feature, M)*
4. TOTP second factor: enrol with QR code, verify, recovery codes; usable for Switch-with-2FA. *(Feature, M)*
5. Phone sign-in via SMS provider, behind a feature flag, only if a provider is approved and funded. *(Feature, M, deferred)*
