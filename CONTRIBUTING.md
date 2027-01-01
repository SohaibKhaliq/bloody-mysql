# Contributing to Bloody MySQL

Thanks for helping build the MySQL/MariaDB client for the Blood language.

## Before you start

- Blood toolchain is pinned to **0.0.28** (`workspace.blood`). Blood is
  pre-alpha and makes no backward-compatibility promises before 1.0, so
  please develop against the pinned version.
- Run `blood guide` for language laws and `blood guide packages` for the
  package model before writing code.

## Development loop

```sh
blood check
blood test bloody_mysql
blood lint
```

All three must pass. CI runs the same commands plus a live MySQL 8.4
integration job on every push and pull request.

For a live check against your own server:

```sh
BLOODY_MYSQL_URL='mysql://user:pass@127.0.0.1:3306/db?ssl-mode=disable' \
  blood run basic.main
```

It prints `PASS` lines and ends with `ALL PASS`.

## Ground rules

- **Never hand-roll cryptography.** Auth scrambles use `std.crypto`
  SHA-1/SHA-256; TLS goes through `pkg/tls`. If a feature needs a primitive
  Blood does not have yet (for example RSA OAEP for caching_sha2 full-auth
  without TLS), say so in the issue/PR instead of inventing one.
- **Fail closed.** Never send a clear password over plain TCP, never accept
  unverified TLS silently, reject oversized/malformed packets.
- **No secrets in the repo.** No passwords, tokens, or real connection
  strings in code, tests, issues, or PRs. Test vectors use dummy values.
- Keep the public API in `bloody_mysql` namespace, documented with `///`
  comments, and add tests for wire-format changes (packet codec, auth,
  row decoding) — known-answer vectors where possible.
- Update `CHANGELOG.md` under an `Unreleased` heading for user-visible
  changes.

## Pull requests

1. Fork, branch from `main`, keep the change focused.
2. Describe what changed, why, and how you tested it (commands + output,
   server version if live-tested).
3. Make sure CI is green.

## Licence

By contributing you agree that your contributions are licensed under the
[MIT License](LICENSE).
