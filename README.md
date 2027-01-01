# Bloody MySQL

![Bloody MySQL](assets/banner.svg)

[![CI](https://github.com/SohaibKhaliq/bloody-mysql/actions/workflows/ci.yml/badge.svg)](https://github.com/SohaibKhaliq/bloody-mysql/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/SohaibKhaliq/bloody-mysql?label=release&color=1f6feb)](https://github.com/SohaibKhaliq/bloody-mysql/releases)
[![Licence: MIT](https://img.shields.io/badge/licence-MIT-1f6feb.svg)](LICENSE)
[![Blood](https://img.shields.io/badge/Blood-0.0.28-b31b1b.svg)](https://blood.dev)
[![MySQL](https://img.shields.io/badge/MySQL-8.4.13%20verified-00758f.svg?logo=mysql&logoColor=white)](#verified-live)
[![MariaDB](https://img.shields.io/badge/MariaDB-10.11.14%20verified-003545.svg?logo=mariadb&logoColor=white)](#verified-live)
[![Tests](https://img.shields.io/badge/tests-20%2F20%20passing-2ea44f.svg)](#development)
[![TLS](https://img.shields.io/badge/TLS-Require%20%7C%20VerifyFull-6f42c1.svg)](#security-notes)

A MySQL / MariaDB wire-protocol client for the [Blood](https://blood.dev)
language, written in Blood. Display name **Bloody MySQL**; Blood package and
namespace name **`bloody_mysql`** (Blood fetched-package names must match
`[a-z][a-z0-9_]*`, so the display name cannot be the package name).

Version **0.1.0**. Toolchain pinned to Blood `0.0.28` in
`workspace.blood`.


> **Security status:** Blood's cryptography and TLS are early pre-alpha and
> unaudited. This package uses `std.crypto` SHA-1/SHA-256 for MySQL
> authentication scrambles and `pkg/tls` + `pkg/tls/io` for optional TLS
> upgrades. Do not use in production until that changes.

## Contents

- [What works in v0.1.0](#what-works-in-v010)
- [Verified live](#verified-live)
- [Install](#install)
- [Quick start](#quick-start)
- [API tour](#api-tour)
- [Security notes](#security-notes)
- [Roadmap](#roadmap)
- [Development](#development)
- [Licence](#licence)

## Highlights

| Area | What you get |
| --- | --- |
| Protocol | MySQL/MariaDB wire protocol in pure Blood — handshake, capability negotiation, packet sequence verification |
| Auth | `mysql_native_password`, `caching_sha2_password` (fast path + full-auth over TLS), auth switch |
| Queries | Text protocol, multi-results, prepared statements with typed parameters and binary rows |
| Transactions | Autocommit, begin/commit/rollback, savepoints |
| TLS | Disable / Prefer / Require / VerifyFull with CA trust store |
| Integration | `sql.Db` adapter (`Dialect.Mysql`), simple connection pool, `mysql://` URL config |
| Safety | Fail-closed auth — no clear password over plain TCP, oversized packets rejected |

## What works in v0.1.0

- Connect/auth over TCP (IPv4, IPv6 literal, DNS), capability negotiation,
  connect attributes, charset/collation selection (`utf8mb4` default).
- Auth plugins: `mysql_native_password`; `caching_sha2_password` fast path
  plus full-auth via clear password over TLS (or explicit
  `allow_clear_password`); `sha256_password` / `mysql_clear_password` clear
  over TLS only. RSA public-key full-auth is planned (see Roadmap) — without
  TLS, a cold `caching_sha2_password` cache will fail closed with
  `Error.Auth` rather than sending a clear password.
- Text protocol `Conn.query`, `Conn.multi_query` + `more_results` /
  `next_result`, `Conn.exec`, `Conn.execute_query(sql, params)`.
- Prepared statements: `Conn.prepare`, `Conn.execute_stmt` with typed
  `Value` parameters, binary row decoding, `Conn.close_stmt`,
  `Conn.reset_stmt`.
- Buffered results only: `QueryResult { columns, rows, affected_rows,
  insert_id, warning_count, status_flags, info, is_result_set }`,
  `fetch_assoc()`, `num_rows()`, `field_count()`, `column(name)`.
- Typed `Value`: Null, Bool, Int, UInt, Real, Text, Bytes, Date, DateTime,
  Time, Decimal (exact string preserved).
- Transactions: `autocommit`, `begin_transaction(flags, name)`, `commit`,
  `rollback`, `savepoint`, `release_savepoint`, `rollback_to_savepoint`,
  `in_transaction`.
- Session commands: `ping`, `select_db`, `set_charset`, `set_names`,
  `stat`, `kill`, `refresh`, `dump_debug_info`, `reset_connection`,
  `field_list`, `get_warnings`, `real_escape_string`.
- Accessors: `affected_rows`, `insert_id`, `warning_count`, `field_count`,
  `errno`, `error`, `sqlstate`, `info`, `thread_id`, `server_info`,
  `server_version`, `protocol_version`, `host_info`,
  `character_set_name`, `get_charset`, `error_list`, `is_tls`,
  `status_flags`, `capability_flags`.
- `Config` + `Config.from_url("mysql://user:pass@host:3306/db?...")` /
  `connect_url`. Password is redacted in `Show`. Unknown URL query keys
  fail closed.
- TLS upgrade with `SslMode.Disable / Prefer / Require / VerifyFull`
  (system roots via `connect`, explicit trust store via
  `connect_with_roots`). `Require`/`VerifyFull` verify chain + identity;
  there is no unverified mode.
- Simple single-owner connection `Pool` (bounded, ping health check on
  reuse, `Error.PoolExhausted` when all checked out). Not a shared /
  concurrent semaphore pool.
- `sql.Db` adapter layers `Open(config)` / `OpenWithRoots(config, roots)`
  so `pkg/sql` code runs on MySQL with `Dialect.Mysql`, plus peer service
  `Mysql.last_server_error()`. v0.1 adapter is single-connection, one
  transaction at a time; `stmt_id` is ignored (no prepared-statement cache
  in the adapter yet).

Verified live against MariaDB 10.11.14 (native password) and, on
1 Jan 2027, against MySQL 8.4.13: `caching_sha2_password` fast-path and
full-auth over TLS, `mysql_native_password`, TLS `Require` and
`VerifyFull` with a CA trust store (`Ssl_cipher`
`TLS_AES_128_GCM_SHA256`), prepared statements, and the full
`examples/basic` suite (`ALL PASS`). Plus a fake-wire-server test and
unit tests.

## Verified live

| Server | Auth | TLS | Result |
| --- | --- | --- | --- |
| MySQL 8.4.13 | `caching_sha2_password` fast path | — | PASS |
| MySQL 8.4.13 | `caching_sha2_password` full-auth (cold cache) | Require + CA, `TLS_AES_128_GCM_SHA256` | PASS |
| MySQL 8.4.13 | `caching_sha2_password` | VerifyFull (hostname + CA) | PASS |
| MySQL 8.4.13 | `mysql_native_password` | — | PASS |
| MySQL 8.4.13 | full `examples/basic` suite | — | ALL PASS |
| MariaDB 10.11.14 | `mysql_native_password` | — | ALL PASS |

Plus 20 unit/fake-wire-server tests: packet codec, length-encoded
ints/strings, auth scramble known-answer vectors, handshake/OK/ERR/EOF/
column parsing, URL parsing, charset ids, escaping, error mapping,
text/binary row decoding.

## Install

```sh
blood pkg add github:SohaibKhaliq/bloody-mysql@v0.1.0
```

Or as a path dependency while developing against a local checkout (as
`examples/basic` does):

```blood
Dep { name: "bloody_mysql", source: .Path { path: "../bloody-mysql" }, caps: [.Clock, .Fs, .Net, .Random] }
```

Consumers must grant the caps above; the package itself depends on `sql`,
`tls`, and `tls.io` from the Blood package index.

## Quick start

```blood
namespace app

pub fn main() -> u8 fails { bloody_mysql.Error } {
    provide { std.sys.Host, tls.Unaudited } { run()? }
}

priv fn run() -> u8
    needs { std.sys.Net, std.sys.Dns, std.sys.Poll, std.sys.Clock, std.sys.Random, std.sys.TlsRoots, std.sys.Stdio, tls.Tls }
    fails { bloody_mysql.Error }
{
    let cfg: bloody_mysql.Config = bloody_mysql.Config.from_url(
        "mysql://alice:secret@127.0.0.1:3306/shop")?
    let conn: bloody_mysql.Conn = bloody_mysql.connect(cfg)?
    defer conn.close()

    // Prepared statement (preferred over escaping):
    let res: bloody_mysql.QueryResult = conn.execute_query(
        "SELECT id, name FROM users WHERE id = ?",
        [bloody_mysql.int(42i64)])?
    std.sys.Stdio.eprintln("rows=${res.num_rows()}")

    conn.ping()?
    0u8
}
```

Full runnable example / live integration check:

```sh
BLOODY_MYSQL_URL='mysql://user:pass@127.0.0.1:3306/db?ssl-mode=disable' \
  blood run basic.main
```

It exercises connect/auth, text query, prepared insert/select with typed
values, transaction + savepoint + rollback, multi-results, duplicate-key
error mapping (errno 1062 / SQLSTATE 23000), pool, and the `sql.Db`
adapter, printing `PASS` lines and `ALL PASS`.

## API tour

- **Connect:** `connect(config)`, `connect_with_roots(config, roots)`,
  `connect_url(url)`. `Conn` is linear; `conn.close()` consumes it.
- **Query:** `conn.query(sql)`, `conn.exec(sql)` (affected rows),
  `conn.execute_query(sql, params)` (text when no params, prepared
  otherwise), `conn.multi_query(sql)` then `conn.more_results()` /
  `conn.next_result()`.
- **Prepared:** `let stmt = conn.prepare(sql)?`,
  `conn.execute_stmt(stmt, params)?`, `conn.reset_stmt(stmt)?`,
  `conn.close_stmt(stmt)`. Parameters are typed `Value`s
  (`bloody_mysql.int/text/bytes/decimal/bool/uint/real/null`, or
  `Value.Date/DateTime/Time`).
- **Errors:** every operation fails with `bloody_mysql.Error`;
  `Error.Server(ServerError { code, sqlstate, message })` carries the exact
  MySQL code. Helpers: `e.errno()`, `e.sqlstate()`, `e.message()`,
  `ServerError.is_unique/is_foreign_key/is_deadlock/...`.
  `map_sql_error(e)` maps onto the `sql.Error` taxonomy.
- **Escaping:** `conn.real_escape_string(s)` exists for the rare
  literal case, but prepared statements are the supported way to pass values. Escaping
  refuses GBK/Big5/SJIS charsets (trail-byte injection class).
- **Pool:** `Pool.open(PoolConfig { config, max_size })`,
  `pool.acquire()?`, `pool.release(move conn)`, `pool.discard(move conn)`,
  `pool.stats()`, `pool.close()`.
- **`sql.Db`:** `provide { bloody_mysql.Open(cfg) } { ... }` then use
  `sql.exec`, `sql.Db.run`, transactions via `sql.InTx`, etc. Note: Blood
  0.0.28 native lowering rejects some generic `sql.*` helpers
  (`sql.query_one<T>`, `sql.scalar<T>`) reachable from `main`; the example
  uses `sql.Db.run` directly. This is a toolchain limitation, not an
  adapter limitation.

## Security notes

- Blood crypto/TLS: early pre-alpha, unaudited (above).
- Clear passwords are never sent over plain TCP unless
  `Config.allow_clear_password` is explicitly true. `mysql_clear_password`
  and SHA-256/caching-SHA2 full-auth require TLS by default.
- `SslMode.Prefer` fails the connection if the server offers TLS but the
  handshake fails (no silent downgrade after an offer).
- `LOAD DATA LOCAL INFILE`: file contents are never sent in v0.1; a server
  request is answered with an empty file. `allow_local_infile` only
  advertises the capability.
- `Config` `Show` redacts the password. Keep credentials out of source;
  the example reads `BLOODY_MYSQL_URL` from the environment.
- Packet sequence numbers are verified; oversized packets are rejected by
  `Config.max_packet_bytes`; I/O/protocol errors close the connection,
  server ERR packets keep it usable.

## Roadmap

- **M2:** unbuffered streaming results, metadata helpers, report mode,
  prepare emulation option, client certificates, init command.
- **M3:** RSA full-auth for `caching_sha2_password` / `sha256_password`
  (needs an RSA OAEP primitive; hand-rolling crypto is out of scope),
  `change_user`, cursors (`COM_STMT_FETCH`), `send_long_data`, compression,
  async/poll, LOAD DATA LOCAL file sending, persistent/shared pooling,
  pooled `sql.Db` adapter with prepared-statement cache, ed25519/dialog
  auth plugins.
- **M4:** client statistics, plugin/middleware layers
  (read/write splitting, query cache, logging hooks).

## Development

```sh
blood check
blood test
blood lint
```

Tests cover packet codec, length-encoded ints/strings, auth scramble
known-answer vectors, handshake/OK/ERR/EOF/column parsing, URL parsing,
charset ids, escaping, error mapping, text/binary row decoding, and a
fake-wire-server connect/query/ping/quit exchange.

## Tags

`blood` · `blood-lang` · `mysql` · `mariadb` · `mysql-driver` ·
`mysql-client` · `wire-protocol` · `database` · `driver` ·
`caching-sha2-password` · `prepared-statements` · `tls` · `open-source`

## Licence

MIT — see [LICENSE](LICENSE). Copyright (c) 2027 Sohaib Khaliq.

## Trademark notice

Bloody MySQL is an independent open-source package. It is not affiliated
with, endorsed by, or sponsored by Oracle. MySQL is a trademark of Oracle
and/or its affiliates; MariaDB is a trademark of MariaDB plc. The names are
used here only to describe protocol compatibility.
