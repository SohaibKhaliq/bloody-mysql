# PHP MySQL surface → Bloody MySQL mapping

Bloody MySQL (`bloody_mysql` package, v0.1.0) mapped against PHP's MySQL
surface as documented on php.net: `mysqli` (OO + procedural + constants),
PDO_MySQL driver specifics, and mysqlnd features. Source URLs are at the end.

Status key:

- **Implemented** — available in v0.1.0 under the equivalent named in the
  table (Blood idiom, not a PHP clone: e.g. `Conn.query` returns a buffered
  `QueryResult`; prepared execution is `Conn.execute_stmt(stmt, params)`).
- **Planned (M2/M3/M4)** — not in v0.1.0. M2 = near-term completeness
  (metadata helpers, unbuffered results, report mode, prepare emulation);
  M3 = advanced protocol (async/poll, compression, LOAD DATA LOCAL file
  sending, change_user, cursors, send_long_data, RSA full-auth for
  caching_sha2/sha256, persistent pooling); M4 = observability/extras
  (statistics, plugin-style layers).
- **N/A** — PHP-runtime-specific (php.ini, Zend memory, C plugin API,
  embedded server, removed/deprecated PHP artefacts), reason in Status.

Notes: (1) mysqli has a dual procedural/OO interface on php.net, so
procedural functions and OO members are inventoried as separate rows even
where they wrap the same operation — counts count PHP surface items, not
distinct operations. (2) Class synopses on php.net render partially in text
fetch; member lists follow each class page's Table of Contents, plus
synopsis-only properties noted as such. (3) `mysqli_warning` is included
because `get_warnings()` returns it. (4) Results in v0.1.0 are always
buffered (`QueryResult`); unbuffered streaming is Planned (M2).

## 1. mysqli class (OO)

| PHP item | Kind | Bloody MySQL equivalent | Status |
|---|---|---|---|
| `mysqli::$affected_rows` | property | `Conn.affected_rows` | Implemented |
| `mysqli::autocommit()` | method | `Conn.autocommit(bool)` | Implemented |
| `mysqli::begin_transaction()` | method | `Conn.begin_transaction(flags?, name?)` | Implemented |
| `mysqli::change_user()` | method | `Conn.change_user(user, pass, db?)` | Planned (M3) |
| `mysqli::character_set_name()` | method | `Conn.character_set_name()` | Implemented |
| `mysqli::close()` | method | `Conn.close()` | Implemented |
| `mysqli::commit()` | method | `Conn.commit(flags?, name?)` | Implemented |
| `mysqli::$connect_errno` | property | ``Error.errno()` on connect failure` | Implemented |
| `mysqli::$connect_error` | property | ``Error.message()` on connect failure` | Implemented |
| `mysqli::__construct() / mysqli::connect()` | method | ``connect(Config)` / `connect_url(url)`` | Implemented |
| `mysqli::debug() (static)` | method | `—` | N/A — PHP/libmysql debug-string facility |
| `mysqli::dump_debug_info()` | method | `Conn.dump_debug_info()` | Implemented |
| `mysqli::$errno` | property | `Conn.errno` | Implemented |
| `mysqli::$error` | property | `Conn.error` | Implemented |
| `mysqli::$error_list` | property | `Conn.error_list` | Implemented |
| `mysqli::escape_string() (alias)` | method | ``Conn.real_escape_string(s)`` | Implemented |
| `mysqli::execute_query()` | method | `Conn.execute_query(sql, params?)` | Implemented |
| `mysqli::$field_count` | property | `Conn.field_count` | Implemented |
| `mysqli::get_charset()` | method | `Conn.get_charset() -> Charset object` | Implemented |
| `mysqli::$client_info` | property | ``CLIENT_INFO` constant` | Implemented |
| `mysqli::$client_version` | property | ``CLIENT_VERSION` constant` | Implemented |
| `mysqli::get_connection_stats()` | method | `Conn.connection_stats()` | Planned (M4) |
| `mysqli::$host_info` | property | `Conn.host_info` | Implemented |
| `mysqli::$protocol_version` | property | `Conn.protocol_version` | Implemented |
| `mysqli::$server_info` | property | `Conn.server_info` | Implemented |
| `mysqli::$server_version` | property | `Conn.server_version` | Implemented |
| `mysqli::get_warnings()` | method | `Conn.get_warnings() -> Warning?` | Implemented |
| `mysqli::$info` | property | `Conn.info` | Implemented |
| `mysqli::init()` | method | `— (use connect options instead)` | N/A — PHP two-step object init before real_connect; deprecated 8.1 |
| `mysqli::$insert_id` | property | `Conn.insert_id` | Implemented |
| `mysqli::kill()` | method | `Conn.kill(process_id) / SQL KILL` | Implemented |
| `mysqli::more_results()` | method | `Conn.more_results()` | Implemented |
| `mysqli::multi_query()` | method | `Conn.multi_query(sql)` | Implemented |
| `mysqli::next_result()` | method | `Conn.next_result()` | Implemented |
| `mysqli::options()` | method | ``Config` fields at connect time` | Implemented |
| `mysqli::ping()` | method | `Conn.ping()` | Implemented |
| `mysqli::poll() (static)` | method | `poll(read, error, reject, timeout)` | Planned (M3) |
| `mysqli::prepare()` | method | `Conn.prepare(sql) -> Stmt` | Implemented |
| `mysqli::query()` | method | ``Conn.query(sql) -> QueryResult` (buffered)` | Implemented |
| `mysqli::quote_string()` | method | `Conn.quote_string(s)` | Planned (M2) |
| `mysqli::real_connect()` | method | ``connect(Config)` (flags via Config fields)` | Implemented |
| `mysqli::real_escape_string()` | method | `Conn.real_escape_string(s) / escape_string` | Implemented |
| `mysqli::real_query()` | method | ``Conn.query(sql)`` | Implemented |
| `mysqli::reap_async_query()` | method | `Conn.reap_async_query()` | Planned (M3) |
| `mysqli::refresh()` | method | `Conn.refresh(flags) / SQL FLUSH` | Implemented |
| `mysqli::release_savepoint()` | method | `Conn.release_savepoint(name)` | Implemented |
| `mysqli::rollback()` | method | `Conn.rollback(flags?, name?)` | Implemented |
| `mysqli::savepoint()` | method | `Conn.savepoint(name)` | Implemented |
| `mysqli::select_db()` | method | `Conn.select_db(db)` | Implemented |
| `mysqli::set_charset()` | method | `Conn.set_charset(charset)` | Implemented |
| `mysqli::set_opt() (alias)` | method | `Conn.options(...) (alias)` | Implemented |
| `mysqli::$sqlstate` | property | `Conn.sqlstate` | Implemented |
| `mysqli::ssl_set()` | method | ``Config.ssl_mode` + `connect_with_roots` (no client cert yet)` | Implemented |
| `mysqli::stat()` | method | `Conn.stat()` | Implemented |
| `mysqli::stmt_init()` | method | `— (use Conn.prepare)` | N/A — PHP two-step stmt init before stmt_prepare |
| `mysqli::store_result()` | method | `Conn.store_result(mode?) -> Result` | Planned (M2) |
| `mysqli::$thread_id` | property | `Conn.thread_id` | Implemented |
| `mysqli::thread_safe()` | method | `—` | N/A — PHP build thread-safety flag |
| `mysqli::use_result()` | method | `Conn.use_result() -> Result (unbuffered)` | Planned (M2) |
| `mysqli::$warning_count` | property | `Conn.warning_count` | Implemented |
| `mysqli::get_`CLIENT_INFO` constant (deprecated method form)` | method | ``CLIENT_INFO` constant` | Implemented |
| `mysqli::get_server_info() (method form)` | method | `Conn.server_info` | Implemented |

## 2. mysqli_stmt class

| PHP item | Kind | Bloody MySQL equivalent | Status |
|---|---|---|---|
| `mysqli_stmt::$affected_rows` | property | `Stmt.affected_rows` | Implemented |
| `mysqli_stmt::attr_get()` | method | `Stmt.attr_get(attr)` | Planned (M3) |
| `mysqli_stmt::attr_set()` | method | `Stmt.attr_set(attr, value)` | Planned (M3) |
| `mysqli_stmt::bind_param()` | method | `typed `Value` params to `Conn.execute_stmt`` | Implemented |
| `mysqli_stmt::bind_result()` | method | `Stmt.bind_result(vars...)` | Planned (M2) |
| `mysqli_stmt::close()` | method | ``Conn.close_stmt(stmt)`` | Implemented |
| `mysqli_stmt::__construct()` | method | `Conn.prepare(sql) (no direct construction)` | N/A — PHP object construction; use prepare |
| `mysqli_stmt::data_seek()` | method | `Stmt.data_seek(offset)` | Planned (M2) |
| `mysqli_stmt::$errno` | property | `Stmt.errno` | Implemented |
| `mysqli_stmt::$error` | property | `Stmt.error` | Implemented |
| `mysqli_stmt::$error_list` | property | `Stmt.error_list` | Implemented |
| `mysqli_stmt::execute()` | method | ``Conn.execute_stmt(stmt, params)`` | Implemented |
| `mysqli_stmt::fetch()` | method | `Stmt.fetch()` | Implemented |
| `mysqli_stmt::$field_count` | property | `Stmt.field_count` | Implemented |
| `mysqli_stmt::free_result()` | method | `Stmt.free_result()` | Implemented |
| `mysqli_stmt::get_result()` | method | ``Conn.execute_stmt(stmt, params) -> QueryResult`` | Implemented |
| `mysqli_stmt::get_warnings()` | method | `Stmt.get_warnings()` | Implemented |
| `mysqli_stmt::$insert_id` | property | `Stmt.insert_id` | Implemented |
| `mysqli_stmt::more_results()` | method | `Stmt.more_results()` | Implemented |
| `mysqli_stmt::next_result()` | method | `Stmt.next_result()` | Implemented |
| `mysqli_stmt::$num_rows` | property | `Stmt.num_rows` | Implemented |
| `mysqli_stmt::$param_count` | property | `Stmt.param_count` | Implemented |
| `mysqli_stmt::prepare()` | method | ``Conn.prepare(sql) -> Stmt`` | Implemented |
| `mysqli_stmt::reset()` | method | ``Conn.reset_stmt(stmt)`` | Implemented |
| `mysqli_stmt::result_metadata()` | method | ``Stmt.columns`` | Implemented |
| `mysqli_stmt::send_long_data()` | method | `Stmt.send_long_data(param, data)` | Planned (M3) |
| `mysqli_stmt::$sqlstate` | property | `Stmt.sqlstate` | Implemented |
| `mysqli_stmt::store_result()` | method | `Stmt.store_result()` | Implemented |
| `mysqli_stmt::$id (undocumented-in-TOC property)` | property | `Stmt.id` | Implemented |

## 3. mysqli_result class

| PHP item | Kind | Bloody MySQL equivalent | Status |
|---|---|---|---|
| `mysqli_result::__construct()` | method | `— (obtained from query/get_result/store_result)` | N/A — PHP object construction from a mysqli handle |
| `mysqli_result::$current_field` | property | `QueryResult (no field cursor)` | Planned (M2) |
| `mysqli_result::data_seek()` | method | `buffered `QueryResult.rows[i]`` | Implemented |
| `mysqli_result::fetch_all()` | method | ``QueryResult.rows` / `fetch_assoc()`` | Implemented |
| `mysqli_result::fetch_array()` | method | ``QueryResult.rows[i].vals` + `fetch_assoc()`` | Implemented |
| `mysqli_result::fetch_assoc()` | method | ``QueryResult.fetch_assoc()`` | Implemented |
| `mysqli_result::fetch_column()` | method | ``QueryResult.rows[i].vals[col]` / `QueryResult.column(name)`` | Implemented |
| `mysqli_result::fetch_field()` | method | ``QueryResult.columns[i]` (Column)` | Planned (M2) |
| `mysqli_result::fetch_field_direct()` | method | ``QueryResult.columns[index]` (Column)` | Implemented |
| `mysqli_result::fetch_fields()` | method | ``QueryResult.columns`` | Implemented |
| `mysqli_result::fetch_object()` | method | ``QueryResult.fetch_assoc()` (no PHP class hydration)` | Implemented |
| `mysqli_result::fetch_row()` | method | ``QueryResult.rows[i]`` | Implemented |
| `mysqli_result::$field_count` | property | ``QueryResult.field_count()`` | Implemented |
| `mysqli_result::field_seek()` | method | ``QueryResult.columns[i]` (no field cursor)` | Planned (M2) |
| `mysqli_result::free() / close() / free_result()` | method | `drop the `QueryResult` value` | Implemented |
| `mysqli_result::getIterator() (IteratorAggregate)` | method | `iterate `QueryResult.rows`` | Implemented |
| `mysqli_result::$lengths` | property | `per-value lengths from `Row.vals`` | Planned (M2) |
| `mysqli_result::$num_rows` | property | ``QueryResult.num_rows()`` | Implemented |
| `mysqli_result::$type (synopsis property)` | property | `always buffered `QueryResult` in v0.1` | Planned (M2) |

## 4. mysqli_driver, mysqli_warning, mysqli_sql_exception

| PHP item | Kind | Bloody MySQL equivalent | Status |
|---|---|---|---|
| `mysqli_driver::$client_info` | property | ``CLIENT_INFO` constant` | Implemented |
| `mysqli_driver::$client_version` | property | ``CLIENT_VERSION` constant` | Implemented |
| `mysqli_driver::$driver_version (deprecated 8.1)` | property | `driver_version()` | Planned (M4) |
| `mysqli_driver::$embedded (removed 8.0)` | property | `—` | N/A — removed in PHP 8.0; embedded server |
| `mysqli_driver::$reconnect (removed 8.2)` | property | `—` | N/A — removed in PHP 8.2 with mysqli.reconnect INI |
| `mysqli_driver::$report_mode` | property | `set_report_mode(flags)` | Planned (M2) |
| `mysqli_driver::embedded_server_start() (removed 7.4)` | method | `—` | N/A — removed in PHP 7.4; embedded server |
| `mysqli_driver::embedded_server_end() (removed 7.4)` | method | `—` | N/A — removed in PHP 7.4; embedded server |
| `mysqli_warning::$message` | property | `Warning.message` | Implemented |
| `mysqli_warning::$sqlstate` | property | `Warning.sqlstate` | Planned (M2) |
| `mysqli_warning::$errno` | property | `Warning.errno` | Implemented |
| `mysqli_warning::__construct() (private)` | method | `—` | N/A — private PHP constructor, disallows direct instantiation |
| `mysqli_warning::next()` | method | `Warning.next()` | Planned (M2) |
| `mysqli_sql_exception::$sqlstate (protected)` | property | `Error.sqlstate` | Implemented |
| `mysqli_sql_exception::getSqlState()` | method | `Error.get_sql_state() / Error.sqlstate` | Implemented |
| `mysqli_sql_exception extends RuntimeException (message/code/file/line/trace/previous)` | feature | `Error type carrying message + errno (code) + sqlstate` | Implemented |

## 5. mysqli procedural functions (mysqli_*)

| PHP item | Kind | Bloody MySQL equivalent | Status |
|---|---|---|---|
| `mysqli_affected_rows()` | function | `Conn.affected_rows` | Implemented |
| `mysqli_autocommit()` | function | `Conn.autocommit` | Implemented |
| `mysqli_begin_transaction()` | function | `Conn.begin_transaction` | Implemented |
| `mysqli_change_user()` | function | `Conn.change_user` | Planned (M3) |
| `mysqli_character_set_name()` | function | `Conn.character_set_name` | Implemented |
| `mysqli_close()` | function | `Conn.close` | Implemented |
| `mysqli_commit()` | function | `Conn.commit` | Implemented |
| `mysqli_connect()` | function | ``connect(Config)` / `connect_url(url)`` | Implemented |
| `mysqli_connect_errno()` | function | ``Error.errno()`` | Implemented |
| `mysqli_connect_error()` | function | ``Error.message()`` | Implemented |
| `mysqli_data_seek()` | function | `QueryResult.data_seek equivalent` | Implemented |
| `mysqli_debug()` | function | `debug(...) (module-level)` | N/A — PHP/libmysql debug-string facility |
| `mysqli_dump_debug_info()` | function | `Conn.dump_debug_info` | Implemented |
| `mysqli_errno()` | function | `Conn.errno` | Implemented |
| `mysqli_error()` | function | `Conn.error` | Implemented |
| `mysqli_error_list()` | function | `Conn.error_list` | Implemented |
| `mysqli_escape_string()` | function | ``Conn.real_escape_string(s)`` | Implemented |
| `mysqli_execute_query()` | function | `Conn.execute_query` | Implemented |
| `mysqli_execute (alias of mysqli_stmt_execute)()` | function | `Conn.execute` | Implemented |
| `mysqli_fetch_all()` | function | `QueryResult.fetch_all equivalent` | Implemented |
| `mysqli_fetch_array()` | function | `QueryResult.fetch_array equivalent` | Implemented |
| `mysqli_fetch_assoc()` | function | `QueryResult.fetch_assoc equivalent` | Implemented |
| `mysqli_fetch_column()` | function | `QueryResult.fetch_column equivalent` | Implemented |
| `mysqli_fetch_field()` | function | `QueryResult.fetch_field equivalent` | Planned (M2) |
| `mysqli_fetch_field_direct()` | function | `QueryResult.fetch_field_direct equivalent` | Implemented |
| `mysqli_fetch_fields()` | function | `QueryResult.fetch_fields equivalent` | Implemented |
| `mysqli_fetch_lengths()` | function | `QueryResult.fetch_lengths equivalent` | Planned (M2) |
| `mysqli_fetch_object()` | function | `QueryResult.fetch_object equivalent` | Implemented |
| `mysqli_fetch_row()` | function | `QueryResult.fetch_row equivalent` | Implemented |
| `mysqli_field_count()` | function | `Conn.field_count` | Implemented |
| `mysqli_field_seek()` | function | `QueryResult.field_seek equivalent` | Planned (M2) |
| `mysqli_free_result()` | function | `QueryResult.free_result equivalent` | Implemented |
| `mysqli_get_charset()` | function | `Conn.get_charset` | Implemented |
| `mysqli_get_`CLIENT_INFO` constant` | function | ``CLIENT_INFO` constant` | Implemented |
| `mysqli_get_client_stats()` | function | `get_client_stats(...) (module-level)` | Planned (M4) |
| `mysqli_get_`CLIENT_VERSION` constant` | function | ``CLIENT_VERSION` constant` | Implemented |
| `mysqli_get_connection_stats()` | function | `Conn.get_connection_stats` | Planned (M4) |
| `mysqli_get_host_info()` | function | `Conn.get_host_info` | Implemented |
| `mysqli_get_links_stats()` | function | `get_links_stats(...) (module-level)` | N/A — PHP persistent-link pool introspection |
| `mysqli_get_proto_info()` | function | `Conn.get_proto_info` | Implemented |
| `mysqli_get_server_info()` | function | `Conn.get_server_info` | Implemented |
| `mysqli_get_server_version()` | function | `Conn.get_server_version` | Implemented |
| `mysqli_get_warnings()` | function | `Conn.get_warnings` | Implemented |
| `mysqli_info()` | function | `Conn.info` | Implemented |
| `mysqli_init()` | function | `init(...) (module-level)` | N/A — PHP two-step object init |
| `mysqli_insert_id()` | function | `Conn.insert_id` | Implemented |
| `mysqli_kill()` | function | `Conn.kill` | Implemented |
| `mysqli_more_results()` | function | `Conn.more_results` | Implemented |
| `mysqli_multi_query()` | function | `Conn.multi_query` | Implemented |
| `mysqli_next_result()` | function | `Conn.next_result` | Implemented |
| `mysqli_num_fields()` | function | `QueryResult.num_fields equivalent` | Implemented |
| `mysqli_num_rows()` | function | ``QueryResult.num_rows()`(...) (procedural wrapper)` | Implemented |
| `mysqli_options()` | function | ``Config` fields` | Implemented |
| `mysqli_ping()` | function | `Conn.ping` | Implemented |
| `mysqli_poll()` | function | `Conn.poll` | Planned (M3) |
| `mysqli_prepare()` | function | `Conn.prepare` | Implemented |
| `mysqli_query()` | function | `Conn.query` | Implemented |
| `mysqli_quote_string()` | function | `Conn.quote_string` | Planned (M2) |
| `mysqli_real_connect()` | function | ``connect(Config)`` | Implemented |
| `mysqli_real_escape_string()` | function | `Conn.real_escape_string` | Implemented |
| `mysqli_real_query()` | function | ``Conn.query(sql)`` | Implemented |
| `mysqli_reap_async_query()` | function | `Conn.reap_async_query` | Planned (M3) |
| `mysqli_refresh()` | function | `Conn.refresh` | Implemented |
| `mysqli_release_savepoint()` | function | `Conn.release_savepoint` | Implemented |
| `mysqli_report()` | function | `report(...) (module-level)` | Planned (M2) |
| `mysqli_rollback()` | function | `Conn.rollback` | Implemented |
| `mysqli_savepoint()` | function | `Conn.savepoint` | Implemented |
| `mysqli_select_db()` | function | `Conn.select_db` | Implemented |
| `mysqli_set_charset()` | function | `Conn.set_charset` | Implemented |
| `mysqli_set_opt (alias of mysqli_options)()` | function | ``Config` fields` | Implemented |
| `mysqli_sqlstate()` | function | `Conn.sqlstate` | Implemented |
| `mysqli_ssl_set()` | function | ``Config.ssl_mode` + `connect_with_roots`` | Implemented |
| `mysqli_stat()` | function | `Conn.stat` | Implemented |
| `mysqli_stmt_affected_rows()` | function | `Stmt/Conn.affected_rows equivalent` | Implemented |
| `mysqli_stmt_attr_get()` | function | `Stmt/Conn.attr_get equivalent` | Planned (M3) |
| `mysqli_stmt_attr_set()` | function | `Stmt/Conn.attr_set equivalent` | Planned (M3) |
| `mysqli_stmt_bind_param()` | function | `Stmt/Conn.bind_param equivalent` | Implemented |
| `mysqli_stmt_bind_result()` | function | `Stmt/Conn.bind_result equivalent` | Planned (M2) |
| `mysqli_stmt_close()` | function | `Stmt/Conn.close equivalent` | Implemented |
| `mysqli_stmt_data_seek()` | function | `Stmt/Conn.data_seek equivalent` | Planned (M2) |
| `mysqli_stmt_errno()` | function | `Stmt/Conn.errno equivalent` | Implemented |
| `mysqli_stmt_error()` | function | `Stmt/Conn.error equivalent` | Implemented |
| `mysqli_stmt_error_list()` | function | `Stmt/Conn.error_list equivalent` | Implemented |
| `mysqli_stmt_execute()` | function | `Stmt/Conn.execute equivalent` | Implemented |
| `mysqli_stmt_fetch()` | function | `Stmt/Conn.fetch equivalent` | Implemented |
| `mysqli_stmt_field_count()` | function | `Stmt/Conn.field_count equivalent` | Implemented |
| `mysqli_stmt_free_result()` | function | `Stmt/Conn.free_result equivalent` | Implemented |
| `mysqli_stmt_get_result()` | function | `Stmt/Conn.get_result equivalent` | Implemented |
| `mysqli_stmt_get_warnings()` | function | `Stmt/Conn.get_warnings equivalent` | Implemented |
| `mysqli_stmt_init()` | function | `Stmt/Conn.init equivalent` | N/A — PHP two-step stmt init |
| `mysqli_stmt_insert_id()` | function | `Stmt/Conn.insert_id equivalent` | Implemented |
| `mysqli_stmt_more_results()` | function | `Stmt/Conn.more_results equivalent` | Implemented |
| `mysqli_stmt_next_result()` | function | `Stmt/Conn.next_result equivalent` | Implemented |
| `mysqli_stmt_num_rows()` | function | `Stmt/Conn.num_rows equivalent` | Implemented |
| `mysqli_stmt_param_count()` | function | `Stmt/Conn.param_count equivalent` | Implemented |
| `mysqli_stmt_prepare()` | function | `Stmt/Conn.prepare equivalent` | Implemented |
| `mysqli_stmt_reset()` | function | `Stmt/Conn.reset equivalent` | Implemented |
| `mysqli_stmt_result_metadata()` | function | `Stmt/Conn.result_metadata equivalent` | Implemented |
| `mysqli_stmt_send_long_data()` | function | `Stmt/Conn.send_long_data equivalent` | Planned (M3) |
| `mysqli_stmt_sqlstate()` | function | `Stmt/Conn.sqlstate equivalent` | Implemented |
| `mysqli_stmt_store_result()` | function | `Stmt/Conn.store_result equivalent` | Implemented |
| `mysqli_store_result()` | function | `Conn.store_result` | Implemented |
| `mysqli_thread_id()` | function | `Conn.thread_id` | Implemented |
| `mysqli_thread_safe()` | function | `Conn.thread_safe` | N/A — PHP build thread-safety flag |
| `mysqli_use_result()` | function | `Conn.use_result` | Planned (M2) |
| `mysqli_warning_count()` | function | `Conn.warning_count` | Implemented |
| `mysqli_embedded_server_start (removed 7.4)()` | function | `embedded_server_start(...) (module-level)` | N/A — removed in PHP 7.4; embedded server |
| `mysqli_embedded_server_end (removed 7.4)()` | function | `embedded_server_end(...) (module-level)` | N/A — removed in PHP 7.4; embedded server |

## 6. mysqli constants (MYSQLI_*) — 111 constants listed on php.net mysqli.constants

| PHP item | Kind | Bloody MySQL equivalent | Status |
|---|---|---|---|
| `MYSQLI_READ_DEFAULT_GROUP` | constant | `constant MYSQLI_READ_DEFAULT_GROUP [Connection options / my.cnf]` | N/A — my.cnf option-group reading (mysqlnd does not read my.cnf) |
| `MYSQLI_READ_DEFAULT_FILE` | constant | `constant MYSQLI_READ_DEFAULT_FILE [Connection options / my.cnf]` | N/A — my.cnf option-file reading (mysqlnd does not read my.cnf) |
| `MYSQLI_OPT_CAN_HANDLE_EXPIRED_PASSWORDS` | constant | `constant MYSQLI_OPT_CAN_HANDLE_EXPIRED_PASSWORDS [Connection options / my.cnf]` | Planned (M3) |
| `MYSQLI_OPT_LOAD_DATA_LOCAL_DIR` | constant | `constant MYSQLI_OPT_LOAD_DATA_LOCAL_DIR [Connection options / my.cnf]` | Planned (M3) |
| `MYSQLI_OPT_CONNECT_TIMEOUT` | constant | `constant MYSQLI_OPT_CONNECT_TIMEOUT [Connection options / my.cnf]` | Implemented |
| `MYSQLI_OPT_COMPRESS` | constant | `constant MYSQLI_OPT_COMPRESS [Connection options / my.cnf]` | Planned (M3) |
| `MYSQLI_OPT_READ_TIMEOUT` | constant | `constant MYSQLI_OPT_READ_TIMEOUT [Connection options / my.cnf]` | Implemented |
| `MYSQLI_OPT_LOCAL_INFILE` | constant | `constant MYSQLI_OPT_LOCAL_INFILE [Connection options / my.cnf]` | Planned (M3) |
| `MYSQLI_OPT_INT_AND_FLOAT_NATIVE` | constant | `constant MYSQLI_OPT_INT_AND_FLOAT_NATIVE [Connection options / my.cnf]` | Implemented |
| `MYSQLI_OPT_NET_CMD_BUFFER_SIZE` | constant | `constant MYSQLI_OPT_NET_CMD_BUFFER_SIZE [Connection options / my.cnf]` | N/A — mysqlnd internal network buffer tuning |
| `MYSQLI_OPT_NET_READ_BUFFER_SIZE` | constant | `constant MYSQLI_OPT_NET_READ_BUFFER_SIZE [Connection options / my.cnf]` | N/A — mysqlnd internal network buffer tuning |
| `MYSQLI_OPT_SSL_VERIFY_SERVER_CERT` | constant | `constant MYSQLI_OPT_SSL_VERIFY_SERVER_CERT [Connection options / my.cnf]` | Implemented |
| `MYSQLI_INIT_COMMAND` | constant | `constant MYSQLI_INIT_COMMAND [Connection options / my.cnf]` | Planned (M2) |
| `MYSQLI_SET_CHARSET_NAME` | constant | `constant MYSQLI_SET_CHARSET_NAME [Connection options / my.cnf]` | Implemented |
| `MYSQLI_SERVER_PUBLIC_KEY` | constant | `constant MYSQLI_SERVER_PUBLIC_KEY [Connection options / my.cnf]` | Planned (M3) |
| `MYSQLI_CLIENT_CAN_HANDLE_EXPIRED_PASSWORDS` | constant | `constant MYSQLI_CLIENT_CAN_HANDLE_EXPIRED_PASSWORDS [Client flags (real_connect)]` | Planned (M3) |
| `MYSQLI_CLIENT_FOUND_ROWS` | constant | `constant MYSQLI_CLIENT_FOUND_ROWS [Client flags (real_connect)]` | Implemented |
| `MYSQLI_CLIENT_SSL_VERIFY_SERVER_CERT` | constant | `constant MYSQLI_CLIENT_SSL_VERIFY_SERVER_CERT [Client flags (real_connect)]` | Implemented |
| `MYSQLI_CLIENT_SSL` | constant | `constant MYSQLI_CLIENT_SSL [Client flags (real_connect)]` | Implemented |
| `MYSQLI_CLIENT_COMPRESS` | constant | `constant MYSQLI_CLIENT_COMPRESS [Client flags (real_connect)]` | Planned (M3) |
| `MYSQLI_CLIENT_INTERACTIVE` | constant | `constant MYSQLI_CLIENT_INTERACTIVE [Client flags (real_connect)]` | Planned (M3) |
| `MYSQLI_CLIENT_IGNORE_SPACE` | constant | `constant MYSQLI_CLIENT_IGNORE_SPACE [Client flags (real_connect)]` | Planned (M3) |
| `MYSQLI_CLIENT_NO_SCHEMA` | constant | `constant MYSQLI_CLIENT_NO_SCHEMA [Client flags (real_connect)]` | Planned (M3) |
| `MYSQLI_CLIENT_MULTI_QUERIES` | constant | `constant MYSQLI_CLIENT_MULTI_QUERIES [Client flags (real_connect)]` | Implemented |
| `MYSQLI_CLIENT_SSL_DONT_VERIFY_SERVER_CERT` | constant | `constant MYSQLI_CLIENT_SSL_DONT_VERIFY_SERVER_CERT [Client flags (real_connect)]` | Implemented |
| `MYSQLI_STORE_RESULT` | constant | `constant MYSQLI_STORE_RESULT [Result modes / fetch modes]` | Implemented |
| `MYSQLI_STORE_RESULT_COPY_DATA` | constant | `constant MYSQLI_STORE_RESULT_COPY_DATA [Result modes / fetch modes]` | N/A — mysqlnd buffer copy-on-write; no effect since PHP 8.1, deprecated 8.4 |
| `MYSQLI_USE_RESULT` | constant | `constant MYSQLI_USE_RESULT [Result modes / fetch modes]` | Planned (M2) |
| `MYSQLI_ASSOC` | constant | `constant MYSQLI_ASSOC [Result modes / fetch modes]` | Implemented |
| `MYSQLI_NUM` | constant | `constant MYSQLI_NUM [Result modes / fetch modes]` | Implemented |
| `MYSQLI_BOTH` | constant | `constant MYSQLI_BOTH [Result modes / fetch modes]` | Implemented |
| `MYSQLI_ASYNC` | constant | `constant MYSQLI_ASYNC [Result modes / fetch modes]` | Planned (M3) |
| `MYSQLI_NOT_NULL_FLAG` | constant | `constant MYSQLI_NOT_NULL_FLAG [Field flags]` | Implemented |
| `MYSQLI_PRI_KEY_FLAG` | constant | `constant MYSQLI_PRI_KEY_FLAG [Field flags]` | Implemented |
| `MYSQLI_UNIQUE_KEY_FLAG` | constant | `constant MYSQLI_UNIQUE_KEY_FLAG [Field flags]` | Implemented |
| `MYSQLI_MULTIPLE_KEY_FLAG` | constant | `constant MYSQLI_MULTIPLE_KEY_FLAG [Field flags]` | Implemented |
| `MYSQLI_BLOB_FLAG` | constant | `constant MYSQLI_BLOB_FLAG [Field flags]` | Implemented |
| `MYSQLI_UNSIGNED_FLAG` | constant | `constant MYSQLI_UNSIGNED_FLAG [Field flags]` | Implemented |
| `MYSQLI_ZEROFILL_FLAG` | constant | `constant MYSQLI_ZEROFILL_FLAG [Field flags]` | Implemented |
| `MYSQLI_AUTO_INCREMENT_FLAG` | constant | `constant MYSQLI_AUTO_INCREMENT_FLAG [Field flags]` | Implemented |
| `MYSQLI_TIMESTAMP_FLAG` | constant | `constant MYSQLI_TIMESTAMP_FLAG [Field flags]` | Implemented |
| `MYSQLI_SET_FLAG` | constant | `constant MYSQLI_SET_FLAG [Field flags]` | Implemented |
| `MYSQLI_NUM_FLAG` | constant | `constant MYSQLI_NUM_FLAG [Field flags]` | Implemented |
| `MYSQLI_PART_KEY_FLAG` | constant | `constant MYSQLI_PART_KEY_FLAG [Field flags]` | Implemented |
| `MYSQLI_GROUP_FLAG` | constant | `constant MYSQLI_GROUP_FLAG [Field flags]` | Implemented |
| `MYSQLI_NO_DEFAULT_VALUE_FLAG` | constant | `constant MYSQLI_NO_DEFAULT_VALUE_FLAG [Field flags]` | Implemented |
| `MYSQLI_ENUM_FLAG` | constant | `constant MYSQLI_ENUM_FLAG [Field flags]` | Implemented |
| `MYSQLI_BINARY_FLAG` | constant | `constant MYSQLI_BINARY_FLAG [Field flags]` | Implemented |
| `MYSQLI_ON_UPDATE_NOW_FLAG` | constant | `constant MYSQLI_ON_UPDATE_NOW_FLAG [Field flags]` | Implemented |
| `MYSQLI_TYPE_DECIMAL` | constant | `constant MYSQLI_TYPE_DECIMAL [Field types]` | Implemented |
| `MYSQLI_TYPE_NEWDECIMAL` | constant | `constant MYSQLI_TYPE_NEWDECIMAL [Field types]` | Implemented |
| `MYSQLI_TYPE_BIT` | constant | `constant MYSQLI_TYPE_BIT [Field types]` | Implemented |
| `MYSQLI_TYPE_TINY` | constant | `constant MYSQLI_TYPE_TINY [Field types]` | Implemented |
| `MYSQLI_TYPE_SHORT` | constant | `constant MYSQLI_TYPE_SHORT [Field types]` | Implemented |
| `MYSQLI_TYPE_LONG` | constant | `constant MYSQLI_TYPE_LONG [Field types]` | Implemented |
| `MYSQLI_TYPE_FLOAT` | constant | `constant MYSQLI_TYPE_FLOAT [Field types]` | Implemented |
| `MYSQLI_TYPE_DOUBLE` | constant | `constant MYSQLI_TYPE_DOUBLE [Field types]` | Implemented |
| `MYSQLI_TYPE_NULL` | constant | `constant MYSQLI_TYPE_NULL [Field types]` | Implemented |
| `MYSQLI_TYPE_TIMESTAMP` | constant | `constant MYSQLI_TYPE_TIMESTAMP [Field types]` | Implemented |
| `MYSQLI_TYPE_LONGLONG` | constant | `constant MYSQLI_TYPE_LONGLONG [Field types]` | Implemented |
| `MYSQLI_TYPE_INT24` | constant | `constant MYSQLI_TYPE_INT24 [Field types]` | Implemented |
| `MYSQLI_TYPE_DATE` | constant | `constant MYSQLI_TYPE_DATE [Field types]` | Implemented |
| `MYSQLI_TYPE_TIME` | constant | `constant MYSQLI_TYPE_TIME [Field types]` | Implemented |
| `MYSQLI_TYPE_DATETIME` | constant | `constant MYSQLI_TYPE_DATETIME [Field types]` | Implemented |
| `MYSQLI_TYPE_YEAR` | constant | `constant MYSQLI_TYPE_YEAR [Field types]` | Implemented |
| `MYSQLI_TYPE_NEWDATE` | constant | `constant MYSQLI_TYPE_NEWDATE [Field types]` | Implemented |
| `MYSQLI_TYPE_ENUM` | constant | `constant MYSQLI_TYPE_ENUM [Field types]` | Implemented |
| `MYSQLI_TYPE_SET` | constant | `constant MYSQLI_TYPE_SET [Field types]` | Implemented |
| `MYSQLI_TYPE_TINY_BLOB` | constant | `constant MYSQLI_TYPE_TINY_BLOB [Field types]` | Implemented |
| `MYSQLI_TYPE_MEDIUM_BLOB` | constant | `constant MYSQLI_TYPE_MEDIUM_BLOB [Field types]` | Implemented |
| `MYSQLI_TYPE_LONG_BLOB` | constant | `constant MYSQLI_TYPE_LONG_BLOB [Field types]` | Implemented |
| `MYSQLI_TYPE_BLOB` | constant | `constant MYSQLI_TYPE_BLOB [Field types]` | Implemented |
| `MYSQLI_TYPE_VAR_STRING` | constant | `constant MYSQLI_TYPE_VAR_STRING [Field types]` | Implemented |
| `MYSQLI_TYPE_STRING` | constant | `constant MYSQLI_TYPE_STRING [Field types]` | Implemented |
| `MYSQLI_TYPE_CHAR` | constant | `constant MYSQLI_TYPE_CHAR [Field types]` | Implemented |
| `MYSQLI_TYPE_GEOMETRY` | constant | `constant MYSQLI_TYPE_GEOMETRY [Field types]` | Implemented |
| `MYSQLI_TYPE_JSON` | constant | `constant MYSQLI_TYPE_JSON [Field types]` | Implemented |
| `MYSQLI_TYPE_VECTOR` | constant | `constant MYSQLI_TYPE_VECTOR [Field types]` | Planned (M2) |
| `MYSQLI_TYPE_INTERVAL (alias of TYPE_ENUM, removed 8.4)` | constant | `constant MYSQLI_TYPE_INTERVAL [Field types]` | N/A — removed in PHP 8.4 |
| `MYSQLI_NEED_DATA` | constant | `constant MYSQLI_NEED_DATA [Statement attr / cursor / bind]` | Planned (M3) |
| `MYSQLI_CURSOR_TYPE_FOR_UPDATE (removed 8.4)` | constant | `constant MYSQLI_CURSOR_TYPE_FOR_UPDATE [Statement attr / cursor / bind]` | N/A — removed in PHP 8.4 |
| `MYSQLI_CURSOR_TYPE_NO_CURSOR` | constant | `constant MYSQLI_CURSOR_TYPE_NO_CURSOR [Statement attr / cursor / bind]` | Planned (M3) |
| `MYSQLI_CURSOR_TYPE_READ_ONLY` | constant | `constant MYSQLI_CURSOR_TYPE_READ_ONLY [Statement attr / cursor / bind]` | Planned (M3) |
| `MYSQLI_CURSOR_TYPE_SCROLLABLE (removed 8.4)` | constant | `constant MYSQLI_CURSOR_TYPE_SCROLLABLE [Statement attr / cursor / bind]` | N/A — removed in PHP 8.4 |
| `MYSQLI_STMT_ATTR_CURSOR_TYPE` | constant | `constant MYSQLI_STMT_ATTR_CURSOR_TYPE [Statement attr / cursor / bind]` | Planned (M3) |
| `MYSQLI_STMT_ATTR_PREFETCH_ROWS (removed 8.4)` | constant | `constant MYSQLI_STMT_ATTR_PREFETCH_ROWS [Statement attr / cursor / bind]` | N/A — removed in PHP 8.4 |
| `MYSQLI_STMT_ATTR_UPDATE_MAX_LENGTH` | constant | `constant MYSQLI_STMT_ATTR_UPDATE_MAX_LENGTH [Statement attr / cursor / bind]` | Planned (M3) |
| `MYSQLI_REPORT_INDEX` | constant | `constant MYSQLI_REPORT_INDEX [Error reporting]` | Planned (M2) |
| `MYSQLI_REPORT_ERROR` | constant | `constant MYSQLI_REPORT_ERROR [Error reporting]` | Planned (M2) |
| `MYSQLI_REPORT_STRICT` | constant | `constant MYSQLI_REPORT_STRICT [Error reporting]` | Planned (M2) |
| `MYSQLI_REPORT_ALL` | constant | `constant MYSQLI_REPORT_ALL [Error reporting]` | Planned (M2) |
| `MYSQLI_REPORT_OFF` | constant | `constant MYSQLI_REPORT_OFF [Error reporting]` | Planned (M2) |
| `MYSQLI_REFRESH_GRANT` | constant | `constant MYSQLI_REFRESH_GRANT [Refresh (deprecated 8.4)]` | Planned (M4) |
| `MYSQLI_REFRESH_LOG` | constant | `constant MYSQLI_REFRESH_LOG [Refresh (deprecated 8.4)]` | Planned (M4) |
| `MYSQLI_REFRESH_TABLES` | constant | `constant MYSQLI_REFRESH_TABLES [Refresh (deprecated 8.4)]` | Planned (M4) |
| `MYSQLI_REFRESH_HOSTS` | constant | `constant MYSQLI_REFRESH_HOSTS [Refresh (deprecated 8.4)]` | Planned (M4) |
| `MYSQLI_REFRESH_REPLICA` | constant | `constant MYSQLI_REFRESH_REPLICA [Refresh (deprecated 8.4)]` | Planned (M4) |
| `MYSQLI_REFRESH_STATUS` | constant | `constant MYSQLI_REFRESH_STATUS [Refresh (deprecated 8.4)]` | Planned (M4) |
| `MYSQLI_REFRESH_THREADS` | constant | `constant MYSQLI_REFRESH_THREADS [Refresh (deprecated 8.4)]` | Planned (M4) |
| `MYSQLI_REFRESH_SLAVE` | constant | `constant MYSQLI_REFRESH_SLAVE [Refresh (deprecated 8.4)]` | Planned (M4) |
| `MYSQLI_REFRESH_MASTER` | constant | `constant MYSQLI_REFRESH_MASTER [Refresh (deprecated 8.4)]` | Planned (M4) |
| `MYSQLI_REFRESH_BACKUP_LOG` | constant | `constant MYSQLI_REFRESH_BACKUP_LOG [Refresh (deprecated 8.4)]` | Planned (M4) |
| `MYSQLI_TRANS_COR_AND_CHAIN` | constant | `constant MYSQLI_TRANS_COR_AND_CHAIN [Transaction flags]` | Implemented |
| `MYSQLI_TRANS_COR_AND_NO_CHAIN` | constant | `constant MYSQLI_TRANS_COR_AND_NO_CHAIN [Transaction flags]` | Implemented |
| `MYSQLI_TRANS_COR_RELEASE` | constant | `constant MYSQLI_TRANS_COR_RELEASE [Transaction flags]` | Implemented |
| `MYSQLI_TRANS_COR_NO_RELEASE` | constant | `constant MYSQLI_TRANS_COR_NO_RELEASE [Transaction flags]` | Implemented |
| `MYSQLI_TRANS_START_READ_ONLY` | constant | `constant MYSQLI_TRANS_START_READ_ONLY [Transaction flags]` | Implemented |
| `MYSQLI_TRANS_START_READ_WRITE` | constant | `constant MYSQLI_TRANS_START_READ_WRITE [Transaction flags]` | Implemented |
| `MYSQLI_TRANS_START_WITH_CONSISTENT_SNAPSHOT` | constant | `constant MYSQLI_TRANS_START_WITH_CONSISTENT_SNAPSHOT [Transaction flags]` | Implemented |
| `MYSQLI_DEBUG_TRACE_ENABLED` | constant | `constant MYSQLI_DEBUG_TRACE_ENABLED [Misc]` | N/A — PHP debug-build trace flag |
| `MYSQLI_IS_MARIADB` | constant | `constant MYSQLI_IS_MARIADB [Misc]` | N/A — PHP build-time client-library flag |

## 7. PDO_MySQL driver specifics (MySQL-only PDO surface)

| PHP item | Kind | Bloody MySQL equivalent | Status |
|---|---|---|---|
| `PDO_MYSQL DSN prefix `mysql:`` | feature | ``Config.from_url("mysql://...")` / `connect_url`` | Implemented |
| `DSN host` | attribute | ``Config.host`` | Implemented |
| `DSN port` | attribute | ``Config.port`` | Implemented |
| `DSN dbname` | attribute | ``Config.database`` | Implemented |
| `DSN user (constructor arg wins)` | attribute | ``Config.user`` | Implemented |
| `DSN password (constructor arg wins)` | attribute | ``Config.password`` | Implemented |
| `DSN unix_socket` | attribute | `connect option unix_socket` | Planned (M2) |
| `DSN charset` | attribute | ``Config.charset` / `Conn.set_charset`` | Implemented |
| `PDO::MYSQL_ATTR_USE_BUFFERED_QUERY / Pdo\Mysql::ATTR_USE_BUFFERED_QUERY` | attribute | `buffered only in v0.1` | Planned (M2) |
| `PDO::MYSQL_ATTR_LOCAL_INFILE` | attribute | `option local_infile` | Planned (M3) |
| `PDO::MYSQL_ATTR_LOCAL_INFILE_DIRECTORY` | attribute | `option local_infile_directory` | Planned (M3) |
| `PDO::MYSQL_ATTR_INIT_COMMAND` | attribute | `option init_command` | Planned (M2) |
| `PDO::MYSQL_ATTR_READ_DEFAULT_FILE` | attribute | `—` | N/A — my.cnf reading; unavailable with mysqlnd |
| `PDO::MYSQL_ATTR_READ_DEFAULT_GROUP` | attribute | `—` | N/A — my.cnf reading; unavailable with mysqlnd |
| `PDO::MYSQL_ATTR_MAX_BUFFER_SIZE` | attribute | `—` | N/A — libmysql buffer; not supported with mysqlnd |
| `PDO::MYSQL_ATTR_DIRECT_QUERY / Pdo\Mysql::ATTR_DIRECT_QUERY` | attribute | `option direct_query (alias of emulate_prepares)` | Planned (M2) |
| `PDO::MYSQL_ATTR_FOUND_ROWS` | attribute | ``Config.found_rows`` | Implemented |
| `PDO::MYSQL_ATTR_IGNORE_SPACE` | attribute | `option ignore_space` | Planned (M3) |
| `PDO::MYSQL_ATTR_COMPRESS` | attribute | `option compress` | Planned (M3) |
| `PDO::MYSQL_ATTR_SSL_CA` | attribute | `explicit trust store via `connect_with_roots`` | Implemented |
| `PDO::MYSQL_ATTR_SSL_CAPATH` | attribute | `explicit trust store via `connect_with_roots`path` | Planned (M2) |
| `PDO::MYSQL_ATTR_SSL_CERT` | attribute | `TLS option ssl_cert` | Planned (M2) — client certificates not yet supported |
| `PDO::MYSQL_ATTR_SSL_CIPHER` | attribute | `TLS option ssl_cipher` | Planned (M2) |
| `PDO::MYSQL_ATTR_SSL_KEY` | attribute | `TLS option ssl_key` | Planned (M2) — client certificates not yet supported |
| `PDO::MYSQL_ATTR_SSL_VERIFY_SERVER_CERT (mysqlnd only)` | attribute | ``SslMode.Require`/`VerifyFull` (always verified)` | Implemented |
| `PDO::MYSQL_ATTR_MULTI_STATEMENTS` | attribute | ``Config.multi_statements`` | Implemented |
| `PDO::MYSQL_ATTR_SERVER_PUBLIC_KEY / Pdo\Mysql::ATTR_SERVER_PUBLIC_KEY` | attribute | `option server_public_key (SHA-256 auth)` | Planned (M3) |
| `PDO::ATTR_AUTOCOMMIT (MySQL/OCI/Firebird only)` | attribute | `Conn.autocommit(bool)` | Implemented |
| `PDO::ATTR_EMULATE_PREPARES (MySQL/OCI/Firebird only; emulated by default)` | attribute | `option emulate_prepares` | Planned (M2) |
| `PDO::ATTR_PERSISTENT with MySQL (incl. named pools)` | attribute | `option persistent / pool` | Planned (M3) |
| `Native prepared statements (MySQL 4.1+)` | feature | ``Conn.prepare` + `Conn.execute_stmt`` | Implemented |
| `Emulated prepares + MySQL-dialect SQL parser (Pdo\Mysql, PHP 8.4)` | feature | `client-side prepare emulation / placeholder parser` | Planned (M2) |
| `PDO::PARAM_INPUT_OUTPUT via bindParam (not properly supported)` | feature | `—` | N/A — documented PDO_MySQL limitation, not a feature to clone |
| `SSL via driver_options only (not setAttribute after connect)` | feature | `TLS options at connect time only` | Implemented |
| `pdo_mysql.debug (php.ini)` | feature | `—` | N/A — php.ini debug setting |
| `Pdo\Mysql class (PHP 8.4 driver subclass)` | feature | `Conn (single connection type)` | N/A — PHP 8.4 PDO subclassing mechanism |

## 8. mysqlnd features (as documented on php.net)

| PHP item | Kind | Bloody MySQL equivalent | Status |
|---|---|---|---|
| `mysqlnd client statistics (mysqli_get_client_stats)` | feature | `client_stats()` | Planned (M4) |
| `mysqlnd connection statistics (mysqli_get_connection_stats)` | feature | `Conn.connection_stats()` | Planned (M4) |
| `mysqlnd statistics: network (bytes/packets sent/received, protocol overhead, OK/EOF/rset/prepare packets)` | feature | `stats.network.*` | Planned (M4) |
| `mysqlnd statistics: result-set (result_set_queries, rows/bytes fetched, buffered vs unbuffered)` | feature | `stats.result_set.*` | Planned (M4) |
| `mysqlnd statistics: COM_* command counters (com_quit, com_query, com_prepare, ...)` | feature | `stats.com.*` | Planned (M4) |
| `mysqlnd statistics: memory (allocations, copy-on-write, result-set memory)` | feature | `stats.memory.*` | Planned (M4) |
| `mysqlnd.collect_statistics (php.ini)` | feature | `option collect_statistics` | Planned (M4) |
| `mysqlnd.collect_memory_statistics (php.ini)` | feature | `option collect_memory_statistics` | Planned (M4) |
| `PHP memory-management integration / memory_limit honoured` | feature | `—` | N/A — Zend Engine allocator integration |
| `Row stored once / copy-on-write result buffers (fetch_data_copy, removed 8.1)` | feature | `—` | N/A — PHP zval copy-on-write internals |
| `mysqlnd.mempool_default_size (php.ini)` | feature | `—` | N/A — mysqlnd internal memory pool tuning |
| `mysqlnd.trace_alloc (php.ini, debug build)` | feature | `—` | N/A — PHP debug-build allocation tracing |
| `Improved persistent connections (p: host prefix, COM_CHANGE_USER on reuse)` | feature | `option persistent + reset on reuse` | Planned (M3) |
| `mysqli_fetch_all() (mysqlnd-only originally)` | feature | ``QueryResult.rows` / `fetch_assoc()`` | Implemented |
| `Asynchronous queries (MYSQLI_ASYNC + poll + reap_async_query)` | feature | `Conn.query_async / poll / reap` | Planned (M3) |
| `mysqlnd plugin API (C PHP-extension plugins intercepting driver calls)` | feature | `—` | N/A — C extension API for PHP; no Blood equivalent in scope |
| `Plugin: PECL/mysqlnd_ms (master/slave read-write splitting, failover)` | feature | `read/write splitting layer` | Planned (M4) |
| `Plugin: PECL/mysqlnd_qc (query cache)` | feature | `query cache layer` | Planned (M4) |
| `Plugin: PECL/mysqlnd_mc (multi-connect / sharding)` | feature | `multi-connect / sharding layer` | Planned (M4) |
| `Plugin: PECL/mysqlnd_pscache (prepared-statement handle cache)` | feature | `stmt handle cache` | Planned (M4) |
| `Plugin: PECL/mysqlnd_sip (SQL-injection protection ruleset)` | feature | `query inspection hook` | Planned (M4) |
| `Plugin: PECL/mysqlnd_uh (user handler / proxy callbacks)` | feature | `user handler hooks` | Planned (M4) |
| `Plugin use-cases: load balancing, monitoring, query logging/auditing, throttling` | feature | `middleware/hooks layer` | Planned (M4) |
| `mysqlnd.debug (php.ini, debug build trace log)` | feature | `—` | N/A — PHP debug-build trace file |
| `mysqlnd.log_mask (php.ini query logging mask)` | feature | `option log_mask / query log hook` | Planned (M4) |
| `mysqlnd.net_read_timeout (php.ini)` | feature | ``Config.read_timeout_ms`` | Implemented |
| `mysqlnd.net_cmd_buffer_size (php.ini)` | feature | `—` | N/A — mysqlnd internal command buffer tuning |
| `mysqlnd.net_read_buffer_size (php.ini)` | feature | `—` | N/A — mysqlnd internal read buffer tuning |
| `mysqlnd.sha256_server_public_key (php.ini)` | feature | `option server_public_key` | Planned (M3) |
| `mysqlnd does not read my.cnf (vs libmysql)` | feature | `no my.cnf reading (by design)` | N/A — documented absence; nothing to implement |
| `PHP streams as transport` | feature | `—` | N/A — PHP streams integration |
| `get_result() / native int+float types (mysqlnd-only in mysqli)` | feature | ``Conn.execute_stmt -> QueryResult`; typed `Value`` | Implemented |

## Counts (computed from the table rows above)

| Section | Rows | Implemented | Planned | N/A |
|---|---:|---:|---:|---:|
| 1. mysqli class (OO) | 62 | 51 | 7 | 4 |
| 2. mysqli_stmt class | 29 | 23 | 5 | 1 |
| 3. mysqli_result class | 19 | 13 | 5 | 1 |
| 4. mysqli_driver, mysqli_warning, mysqli_sql_exception | 16 | 7 | 4 | 5 |
| 5. mysqli procedural functions (mysqli_*) | 108 | 85 | 16 | 7 |
| 6. mysqli constants (MYSQLI_*) — 111 constants listed on php.net mysqli.constants | 111 | 66 | 34 | 11 |
| 7. PDO_MySQL driver specifics (MySQL-only PDO surface) | 36 | 14 | 16 | 6 |
| 8. mysqlnd features (as documented on php.net) | 32 | 3 | 19 | 10 |
| **Total** | **413** | **262** | **106** | **45** |

Arithmetic: section rows sum = 62 + 29 + 19 + 16 + 108 + 111 + 36 + 32 = 413. Status sum = Implemented 262 + Planned 106 + N/A 45 = 413 = total 413. Implemented share = 262/413 = 63.4% of inventoried PHP surface items (procedural+OO duplicates counted separately, per note 1).

## Source URLs (php.net)

- https://www.php.net/mysqli
- https://www.php.net/manual/en/class.mysqli.php
- https://www.php.net/manual/en/class.mysqli-stmt.php
- https://www.php.net/manual/en/class.mysqli-result.php
- https://www.php.net/manual/en/class.mysqli-driver.php
- https://www.php.net/manual/en/class.mysqli-warning.php
- https://www.php.net/manual/en/class.mysqli-sql-exception.php
- https://www.php.net/manual/en/mysqli.constants.php
- https://www.php.net/mysqli_connect
- http://www.php.net/mysqli.quickstart.dual-interface
- https://www.php.net/ref.pdo-mysql.connection
- https://www.php.net/manual/en/class.pdo-mysql.php
- https://www.php.net/pdo.setattribute
- https://www.php.net/pdo.construct
- https://www.php.net/manual/en/pdo.connections.php
- https://www.php.net/mysqlnd.stats
- https://www.php.net/manual/en/mysqlnd.config.php
- https://www.php.net/manual/it/mysqlnd.plugin.php
