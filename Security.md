- Sign-in, two-factor codes, password-reset requests and the first-run setup are rate limited by the app itself,
  per visitor address and per account (10 wrong passwords lock an account for 15 minutes). The nginx example adds
  its own limit on top. Password checks (Argon2id, ~19 MB each) run at most two at a time, so a burst of sign-in
  attempts can't run the server out of memory.
- Every API endpoint is checked by an automated permission test in CI (`tests/authz.py`), and the image and libraries
  are scanned for known vulnerabilities on every push and weekly.
- Sessions are random 256-bit tokens in an `HttpOnly`, `SameSite=Lax` cookie (`Secure` over HTTPS); only a hash is
  stored. Passwords use Argon2id.
- Every request that changes something, and every WebSocket, must come from `KANB_URL` (CSRF protection).
- Files are permission-checked on every download. Only common image types are shown inline; everything else downloads
  with `nosniff` and a sandboxing Content-Security-Policy. Markdown is sanitized and the app ships a strict CSP.
- Boards you can't access answer "not found", so their existence isn't revealed.
- Secrets in the database are encrypted with AES-256-GCM using `SECRET_KEY`.
- Webhooks and push notifications only go to public internet addresses unless an admin allows private ones.
- Calendar feed links contain a random token; only its hash is stored, and making a new link revokes the old one.
- Public board links contain a random 256-bit token. They are read-only, list people by display name only (no
  emails; usernames appear only where someone wrote an @mention), are marked `noindex`, and stop working when the board is archived, the link is replaced or turned off, or an
  admin turns public links off. The token is stored as is, so board managers can copy the link again later (anyone who
  can read the database can read the board anyway).
- Single sign-on uses the authorization code flow with PKCE, `state` and `nonce`, bound to the browser by a
  short-lived cookie, so a sign-in can't be replayed or finished in another browser. The ID token comes straight
  from the provider's token endpoint over TLS (which is why the provider must use https); its issuer, audience,
  expiry and nonce are checked. Accounts are tied to the provider's permanent user id; an email address links an
  existing account only when the provider says it's verified. The client secret is encrypted like the SMTP password.
- API tokens are random 256-bit values starting with `kanb_` (so secret scanners recognise leaked ones); only a hash is
  stored. They act as their owner with the owner's board permissions, read-only tokens may only read, and no token
  can manage tokens, passwords, two-factor sign-in, devices, single sign-on or the account's email address. A reset
  password, an admin's "sign out everywhere", and turning on "Require single sign-on" (except for super admins)
  revoke them. Other `Authorization` headers (a reverse proxy's Basic auth) are ignored.
- Signing someone out (or deactivating them) also ends the live updates in tabs they already have open, within a
  minute. Sign-ins, failed sign-ins and admin actions are recorded in the activity log (Admin → Activity).

Found a security problem? Open a GitHub issue, or if the details could put existing installs at risk, contact the
maintainer through their GitHub profile first.
