This page describes how Kanb protects accounts, sessions, files and stored data.

## Reporting a vulnerability

Report it privately through [GitHub's private reporting](https://github.com/Jadepat-C/kanb/security/advisories/new)
(the repository's *Security* tab → *Report a vulnerability*), not in a public issue. The
[security policy](https://github.com/Jadepat-C/kanb/blob/master/SECURITY.md) lists the supported versions and what
happens after a report.

## Authentication

- **Passwords** are hashed with Argon2id. Password checks (about 19 MB each) run at most two at a time, so a burst of
  sign-in attempts cannot exhaust the server's memory.
- **Rate limits:** sign-in, two-factor codes, password-reset requests and the first-run setup are rate limited per
  visitor address and per account. Ten wrong passwords lock an account for 15 minutes. The nginx example adds its own
  limit on top.
- **Two-factor sign-in** with an authenticator app, optional or required for everyone.
- **Single sign-on** uses the authorization code flow with PKCE, `state` and `nonce`, bound to the browser by a
  short-lived cookie, so a sign-in cannot be replayed or completed in another browser.
  - The ID token is fetched directly from the provider's token endpoint over TLS (the provider must use HTTPS); its
    issuer, audience, expiry and nonce are verified.
  - Accounts are tied to the provider's permanent user ID. An email address links an existing account only when the
    provider marks it as verified.
  - The client secret is encrypted like the SMTP password.

## Sessions and requests

- **Sessions** are random 256-bit tokens in an `HttpOnly`, `SameSite=Lax` cookie (`Secure` over HTTPS). Only a hash
  is stored.
- **CSRF protection:** every request that changes data, and every WebSocket connection, must come from `KANB_URL`.
- **Signing out** someone, or deactivating them, also closes the live-update connections in tabs they already have
  open, within one minute.

## API tokens

- Random 256-bit values starting with `kanb_`, so secret scanners recognise leaked tokens. Only a hash is stored.
- A token acts as its owner, with the owner's board permissions. Read-only tokens can only read.
- No token can manage tokens, passwords, two-factor sign-in, devices, single sign-on or the account's email address.
- Tokens are revoked by a password reset, by an administrator's "sign out everywhere", and by enabling "Require single
  sign-on" (except for super administrators).
- Other `Authorization` headers, such as a reverse proxy's Basic authentication, are ignored.

## Files and content

- Every download is permission-checked by the application; the file store is never exposed to the internet.
- Only common image types are displayed inline. Everything else is downloaded with `nosniff` and a sandboxing
  Content-Security-Policy.
- Markdown is sanitized, and the application sends a strict Content-Security-Policy.
- Boards you cannot access return "not found", so their existence is not revealed.
- **Email addresses** are private: a profile card shows one only if its owner chooses to, or if a super administrator
  shows everyone's (Admin → Security). Turning that on asks for confirmation and is recorded in the activity log.

## Stored secrets

- Secrets in the database (SMTP password, webhook tokens, two-factor secrets, single sign-on client secrets) are
  encrypted with AES-256-GCM using `SECRET_KEY`.
- Webhooks and push notifications are sent only to public internet addresses unless an administrator allows private
  ones.

## Shared links

- **Calendar feed links** contain a random token. Only its hash is stored, and creating a new link revokes the old
  one.
- **Public board links** contain a random 256-bit token.
  - They are read-only and marked `noindex`.
  - People are listed by display name only: no email addresses, and usernames appear only where someone wrote an
    @mention.
  - They stop working when the board is archived, the link is replaced or disabled, or an administrator disables
    public links for the whole site.
  - The token is stored as is, so board managers can copy the link again later. Anyone who can read the database can
    read the board anyway.

## Auditing and testing

- Sign-ins, failed sign-ins and administrative actions are recorded in the activity log (Admin → Activity).
- Every API endpoint is covered by an automated permission test in CI (`tests/authz.py`).
- The image and its libraries are scanned for known vulnerabilities on every push and weekly.
