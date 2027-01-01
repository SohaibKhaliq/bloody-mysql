# Changelog

## 0.1.0 — private pre-public

First version, uploaded private for owner review. Licence TBD by owner
before public release; all rights reserved meanwhile.

- MySQL/MariaDB wire protocol client in Blood (`bloody_mysql` package):
  handshake, capability negotiation, connect attributes, charset/collation.
- Auth: `mysql_native_password`, `caching_sha2_password` fast path +
  TLS clear-password full-auth, `sha256_password` / `mysql_clear_password`
  over TLS. RSA full-auth planned.
- Text queries, multi-results, prepared statements with typed parameters
  and binary rows, buffered `QueryResult`, typed `Value`.
- Transactions with savepoints, session commands (ping, select_db, stat,
  kill, refresh, dump_debug_info, reset_connection, field_list,
  get_warnings), escaping helper.
- `Config` + `mysql://` URL parsing, timeouts, TLS modes
  (Disable/Prefer/Require/VerifyFull) via Blood `pkg/tls`.
- Simple single-owner connection pool.
- `sql.Db` adapter (`Open` / `OpenWithRoots`, single-connection) with
  `Dialect.Mysql` and `Mysql.last_server_error` peer service.
- PHP mapping inventory in `docs/php-mapping.md`: 413 items inventoried,
  262 implemented, 106 planned, 45 N/A.
- Verified: `blood check`, `blood test` (20 tests), `blood lint` clean;
  live example against MariaDB 10.11.14. MySQL 8 / live TLS /
  caching_sha2 live verification still owed.
