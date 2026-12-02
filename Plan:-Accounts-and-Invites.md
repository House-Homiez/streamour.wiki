# Plan: Accounts and Invites

Multiple people, each with their own account, progress and settings. Nobody can sign up on their own: an owner hands out an invite, the invite expires, and the new account must verify its email before it's usable.

Depends on [[Plan: Foundation]].

## User stories

- As the owner, I can invite someone by generating a link I paste to them, or by typing their email and having the site send the invite.
- As the owner, I can see outstanding invites, when they expire, and revoke one.
- As an invitee, I open the link, set a display name and password (or choose Google sign-in, see [[Plan: Sign-in Methods]]), verify my email, and I'm in.
- As any user, I have my own continue-watching row, progress, volume and subtitle settings on every device.
- As the owner, I can see all members, change roles, and disable an account.
- As an owner, I can promote another member to owner.

## Roles

| Role | Can |
|---|---|
| **Owner** | Everything: invite, manage members and roles, run media tools, see server status. Several people can be owners. |
| **Member** | Watch, manage own profile/settings/sessions, friends features. |
| **Disabled** | Nothing; sessions revoked; kept so progress isn't lost if re-enabled. |

Only two real roles on purpose. If a middle tier is ever needed (e.g. "can run media tools but not manage members") it can be added later as a permission flag rather than a new role.

## Invites

```
invites   id, token_hash, created_by, email (nullable), role, expires_at,
          max_uses (default 1), use_count, revoked_at, created_at
```

- **Link invite**: owner clicks "Create invite link", picks expiry (default 7 days; options 1 day / 7 days / 30 days) and optionally restricts it to an email. Site shows the link once; copy button.
- **Email invite**: owner types an email; the site creates a 1-use invite bound to that email and sends it. The accept page pre-fills and locks the email field, so the account's email is verified by the act of using the link.
- Tokens are random (32 bytes, URL-safe), only the hash is stored, single-use by default. A "household link" can be created with `max_uses > 1` for handing to several people at once.
- Expired, revoked or exhausted tokens show a friendly page telling the person to ask for a new invite.
- The owner's invite list shows: who created it, for whom, expiry, status, and lets them copy (while valid) or revoke.

## Sign-up and verification

1. Open `/invite/<token>`. Server validates the token, shows the form.
2. Fill display name, email (locked if the invite is email-bound), password. Or "Continue with Google" if enabled.
3. Account is created with `email_verified_at = null` unless the email came from the invite. A 6-digit code is emailed; entering it verifies.
4. **Unverified accounts can't watch.** They land on a "check your email" page with resend. This keeps the rule simple: verified email is the baseline identity for every account, which is what 2FA codes and account recovery rely on later.

Password reset: "Forgot password" emails a code, same mechanism as verification.

## Settings page (new)

`/settings` with sections: Profile (name, avatar), Account (email, change password), Sign-in methods (see next plan), Sessions (list + revoke), Privacy (see Friends plan). Owners get an extra **Admin** section: Members, Invites, Media tools, Server.

## Migration from the shared password

For one release the old `AUTH_PASSWORD` keeps working and signs you in as the first owner account, which is created on first boot from `OWNER_EMAIL`. The owner verifies that email and invites everyone else. The release after that removes the shared password.

## Security notes

- Invite tokens, verification codes and session tokens are stored hashed.
- Codes are 6 digits, expire in 10 minutes, 5 attempts then invalidated.
- Sign-in and code endpoints are rate-limited per IP and per account.
- Owners can't demote the last owner or disable themselves.
- Invite links are sensitive: the UI says so and shows them once.

## Open questions

- ~~Members inviting?~~ No. Owners only. Decided.
- ~~Default invite expiry: 7 days?~~ 7 days, with 1 and 30 as options. Decided.
- ~~Avatar: upload or generated?~~ Both: upload (stored in Postgres, [[Decisions]] #21), initials when there is none.
- ~~Usernames?~~ Yes. [[Decisions]] #18.
- Email verification by code is **not built**: see [[Decisions]] #20. The "unverified accounts can't watch" rule above is therefore not enforced yet.

## Issues

1. #11 Users and roles; owner bootstrap from `OWNER_EMAIL`; legacy password → owner for one release. **Done.**
2. #12 Invite model + owner UI (`/admin`): create link / send email, list, revoke. **Done** (PR #64).
3. #13 Accept-invite flow (`/invite/<token>`): username, email, password. **Done** (PR #64), without verification codes.
4. #14 Settings page (`/settings`): profile, picture, password, signed-in devices. **Done** (PR #64).
5. #15 Admin → Members: list, change role, disable/enable. **Done** (PR #64).
6. #16 Forgot-password flow. *(Feature, S)*
7. #17 Remove the shared password, once the owner has set a username and password of their own. *(Chore, XS)*
