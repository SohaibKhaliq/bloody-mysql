# Security Policy

## Status

Bloody MySQL is v0.1.x. Blood's cryptography and TLS are **early pre-alpha
and unaudited**; this package builds on them (`std.crypto`, `pkg/tls`).
Do not use it in production until that changes.

Design choices that protect you today:

- Clear passwords are never sent over plain TCP: `caching_sha2_password`
  full-auth and `sha256_password` / `mysql_clear_password` require TLS
  (or an explicit `allow_clear_password` opt-in).
- TLS modes are Disable / Prefer / Require / VerifyFull — there is no
  silent unverified mode, and Prefer fails rather than downgrading after
  the server offers TLS.
- Packet sequence numbers are verified and oversized packets rejected.

## Reporting a vulnerability

Please do not open a public issue for a security problem. Use GitHub's
private vulnerability reporting on this repository
(Security tab → Report a vulnerability), or contact the maintainer
through the email on the GitHub profile. Include the affected version,
server type/version, and a minimal reproduction without real credentials.
