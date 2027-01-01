# bcloud v2.8.0

## Quick start for agents

Start with `bcloud bicep audit . --json`. Use `bcloud --version` to check the installed build and `bcloud bicep --help` for syntax. In managed repositories follow the local runner and approval rules. In other repositories, run the CLI directly. A missing command exits 2.

Pass `--root DIR` to limit file access. Exit 0 means success, 1 means findings, refusal or failure, and 2 means usage. `BCLOUD_OFF=1` disables inspections and MCP tool calls. The self-tests still run.

The environment auditor unwraps single-line YAML quotes. Empty quotes, `null # note` and comment-only values fail `--require`. Quoted hashes and URL fragments stay intact.
A quoted `DATABASE_URL` works with `pg --env-file`. Each JSON key keeps its own value, including duplicate keys.

Use `bcloud pg query --help`, `bcloud docker logs --help` or `bcloud env-audit --help` without a connection. Missing targets, unknown options and repeated single-use flags return 2. An unknown flag or MCP argument is named when it is a plain lowercase word, cut at `=`, so a value is never repeated. With `--json`, usage errors give one hint on stderr and a structured error on stdout.

Global `--root` and `--json` work before or after commands, including `mcp` and `torture-check`.
Valued options accept `--flag=value`. Only `pg query` takes `--max-rows`.

Looks at PostgreSQL databases, Docker containers, Bicep files and `.env` files without showing a secret. A command line
tool and an MCP server in one binary. Pure Blood `0.0.28` with no Python, no `psql`, no `docker` and no `az` program behind it.

```sh
blood build --release -o ./bcloud
export DATABASE_URL=...                    # or --env-file FILE --key KEY
./bcloud pg query "SELECT id, comment, password_hash FROM users"
```
```
id | comment | password_hash
1 | a fine comment | [REDACTED]
(1 rows)
```

## Commands

| Command | Shows |
|---|---|
| `bcloud pg migrate-check FILE` | rolling compatibility, locks, rewrites and sample hazards |
| `bcloud pg analyze FILE` | grouped SQL and sequential scan context |
| `bcloud pg plan-drift --baseline FILE --candidate FILE` | cost, scan, join and row changes |
| `bcloud verify --mode fixture\|dry-run\|remote` | local checks, a plan or a confirmed read-only probe |
| `bcloud pg query <sql>` | the rows of one `SELECT`, `WITH ... SELECT`, `EXPLAIN` or `SHOW` |
| `bcloud pg explain <sql> [--warn-seqscan]` | five lines of plan estimates and warnings, with no row data |
| `bcloud pg schema [table]` | tables, columns and types, with the sensitive column names marked |
| `bcloud env diff <a> <b>` | key names missing from or extra in the second file |
| `bcloud env-audit <file>` | keys, line numbers, empty, doubled and missing keys. Never a value |
| `bcloud docker ps [--all]` | containers |
| `bcloud docker logs <container>` | the end of a log, redacted |
| `bcloud docker inspect <container>` | state, ports, mounts and the names of the environment |
| `bcloud bicep audit [dir]` | hardcoded secrets, public access, weak TLS, syntax diagnostics and all resources (exits 1 on high-severity findings) |
| `bcloud mcp` | the MCP server on stdin and stdout |
| `bcloud torture-check --all` | attacks this build and counts the bytes that leak |

`--json` gives JSON, `--root DIR` sets the folder that no file may lead out of. Exit status: `0` fine (or medium/low `bicep audit` findings only), `1` refused, failed or high-severity/audit findings, `2` wrong usage. `BCLOUD_OFF=1` returns disabled inspection results. MCP tool calls report disabled. Help, version and torture checks remain available.

### Check migrations and plans offline

Use UTF-8 files of up to 8 MiB each below `--root`. The examples in [examples/pg](examples/pg) include a narrowing migration and a slower plan. Both examples exit 1.

```sh
bcloud pg migrate-check examples/pg/change.sql --before examples/pg/schema.sql --sample-json examples/pg/rows.json --json
bcloud pg analyze examples/pg/calls.jsonl --schema examples/pg/schema.sql --json
bcloud pg plan-drift --baseline examples/pg/baseline.json --candidate examples/pg/candidate.json --json
```

**Migrations.** Supply a `CREATE TABLE` schema and a JSON array of row objects, a single row, or rows under a table name. Keys match column names. The report counts sampled values and identifies empty strings, zero, minus one, null, the string `"NaN"` and strings at the new character limit. It compares character counts, signed integer ranges and decimal precision and scale. Samples never appear in the report.

In `--before` and the migration, `users` and `public.users` refer to the same table. `DROP NOT NULL` accepts null samples. `SET NOT NULL` and a new `NOT NULL` column reject them. On PostgreSQL 9.2+, keeping or increasing a known `varchar` limit or changing it to `text` without `USING` leaves `rewrite_risk` false for that change. The `ACCESS EXCLUSIVE` lock still applies.

Read hazards by statement number. The rolling compatibility score is binary. A known or possible contract break scores 0 and exits 1. A score of 100 means no break detected. Check lock and rewrite risks independently. A blocking index build takes a SHARE lock and can block writes even with compatible code. The analyzer estimates worst-case locks and possible rewrites. It does not simulate data, defaults, triggers or all PostgreSQL syntax. Unclassified operations require review. Use `--dsn auto` or another local DSN to compare with the current catalog on loopback or a Unix socket. The catalog query is read-only. No migration statement runs.

**Workloads.** Use semicolon-separated SQL or one JSON object per line. Supply `sql` or `query`, plus optional `call_site`, `duration_ms`, `rows`, `request_id` or `trace_id`, `table_rows` and `plan` (EXPLAIN JSON). Literals become `$?` and literal lists become `IN ($...)`. Identifiers and call sites use stable hashes. Each group reports count, total time, nearest-rank p95 and average rows. Missing metrics count as zero. Three or more calls in one trace flag a possible N+1. Without trace IDs the group count is the fan-out.

For a sequential scan, supply the whole table estimate separately from the rows the plan returns. Under 1,000 relation rows is a small lookup. At most 10% selected on a larger table triggers an index review. A simple equality, including a plan filter such as `((status)::text = 'active'::text)`, can produce a quoted `CREATE INDEX CONCURRENTLY` suggestion when the guarded query confirms the names. An optional schema further restricts the suggestion. Check existing indexes before use.

**Plan drift.** Supply EXPLAIN JSON or arrays of `{"name":"lookup","plan":[{"Plan":{...}}]}` objects with unique, matching names. Order may differ. The report compares total cost, child nodes by position, and row estimates. Higher cost, index to sequential scans and hash or merge joins changed to nested loops exit 1. Row deltas alone are informational. A zero baseline cost and positive candidate produce a null ratio. Query names are hashed.

### Choose a verification mode

```sh
bcloud verify --mode fixture --json
bcloud verify --mode dry-run --target bicep:. --json
bcloud verify --mode dry-run --target sql:query.sql --json
bcloud verify --mode dry-run --target env:settings.json --json
bcloud verify --mode dry-run --target TEST_POSTGRES_DSN --json
bcloud verify --mode remote --target TEST_POSTGRES_DSN --confirm-remote --json
```

- `fixture` runs deterministic, built-in checks. It refuses targets and confirmation.
- `dry-run` checks configuration and the selected local audit or PostgreSQL target without connecting. Omit the target to plan the fixed database probe without credentials. The estimate includes outgoing PostgreSQL query and termination frames. Login and server replies vary and are excluded. Local audits transfer zero bytes. The `receipt` is a V04 `bsafe.handle.HandleEnvelope`. Validate it with `bsafe.handle.decode_envelope`.
- `remote` requires explicit confirmation. It accepts a DSN or variable name and defaults to `DATABASE_URL`. Host policy still applies. It checks read-only mode inside a real transaction and returns a cleanup receipt after rollback and disconnect. It never runs SQL from an input file. Use a protected local tunnel for remote databases.

### Connect to PostgreSQL

Use `DATABASE_URL` by default, `--url-env NAME`, or `--env-file FILE [--key NAME]`. You can also give
`--dsn` a variable name, PostgreSQL URI or keyword DSN. Prefer a variable for credentials.
Other users may see command arguments. Use only one connection source.

```sh
bcloud pg schema --dsn auto --json
bcloud pg schema --dsn TEST_POSTGRES_DSN --json
bcloud pg query 'SELECT 1' --dsn 'host=/tmp/pg port=5432 dbname=shop user=reader sslmode=disable'
bcloud pg explain 'SELECT 1' --dsn 'postgresql:///shop?host=/tmp/pg&port=5432&options=-c%20search_path%3Dpublic'
```

Inside a `btest --postgres auto` run, `--dsn auto` tries `TEST_POSTGRES_DSN`, `TEST_POSTGRES_URL`,
then `DATABASE_URL`. With none set it uses the same defaults as `--dsn env`. Missing fields use
`PGHOST`, `PGPORT`, `PGDATABASE` and `PGUSER`, then localhost, 5432, the selected user for the database
and postgres for the user. An absolute host path selects the directory containing `.s.PGSQL.<port>`.
Other hosts must pass the normal host check. Repeated fields and unknown options fail.

Use `application_name`, `connect_timeout` (TCP seconds, capped at 30) and `sslmode=disable`.
The client also accepts `allow` and `prefer` in plain text. It cannot provide TLS. Startup `options`
accepts simple `-c name=value` settings for search_path, timezone, datestyle, application_name and
statement, lock and idle-in-transaction timeouts. The read-only session sets its own timeouts.
JSON successes include `target.host`, `target.port`, `target.database` and `target.dsn`. The summary
uses these coordinates only. Credentials and startup options stay out of it.

### Write a read-only query

Both query and explain accept `DISTINCT ON`, `WITH [RECURSIVE]` with SELECT or VALUES bodies,
`LATERAL` subqueries, `CASE WHEN`, `COALESCE`, `NULLIF`, `FILTER (WHERE ...)`, window functions
with `OVER (PARTITION BY ... ORDER BY ...)`, `AT TIME ZONE` and `INTERVAL`. Use built-in casts such as
`::jsonb`, `::json`, `::text[]`, `::int`, `::bigint`, `::uuid`, `::timestamptz`, `::numeric`, `::boolean`
and `::date`. JSON operators include `->`, `->>`, `#>`, `#>>`, `@>`, `<@`, `?`, `?|` and `?&`.
For all nine operators, put a text literal, integer, positional parameter or `ARRAY` of those values
on the right. For example, use `data->>'kind'`, `data#>>ARRAY['item',$1]` or `data @> $1::jsonb`.
A column, function or concatenation on the right returns `sql_refused` before connection.
The guard checks decoded keys in nested JSON objects and arrays independently of the values.
Sensitive key names are refused. Computed text remains redacted. Writes, data-changing CTEs,
unlisted functions and multiple statements in one SQL argument are refused.

```sh
bcloud pg query 'SELECT $1::int + $2::int AS total' --param 5 --param 9 --json
bcloud pg explain "SELECT DISTINCT ON (id) data::jsonb->>'kind' FROM events ORDER BY id"
```

Repeat `--param VALUE` in order from `$1`. PostgreSQL receives text values in a separate Bind message.
Reuse an index in SQL as needed. Use `--param=-1` for a negative value. Missing, unused, malformed or
skipped indexes exit 2 before connection. The limit is 256 values and 1 MiB total.

### Check a PostgreSQL plan

```sh
bcloud pg explain 'SELECT id FROM widgets' --warn-seqscan
bcloud pg explain 'SELECT id FROM widgets' --warn-seqscan --json
```

For a batch, give each statement its own `--sql` flag. Supply 1 to 64 statements and use the same
parameter list for each. Each accepted statement opens a separate read-only transaction and connection.
JSON `results` contains a one-based `index` and a `result` with estimates or an error. A failed
plan does not stop later entries. The batch exits 1 if any plan failed.

```sh
bcloud pg explain --sql 'SELECT 1' --sql 'SELECT count(*) FROM widgets' --json
```

For a single plan pass a single `SELECT` or `WITH ... SELECT`, optionally prefixed with `EXPLAIN`. The usual connection options and
SQL checks apply. The server receives `EXPLAIN (FORMAT JSON)` in a read-only transaction. The command refuses
`ANALYZE` and writes. It discards filters, expressions and raw plan text.

The five lines give total cost, estimated output rows, node count, sequential scan count and warnings.
JSON uses `total_cost`, `estimated_rows`, `plan_nodes`, `seq_scans` and `warnings`. Add `--warn-seqscan` to name
each scanned table once. A name absent from the query appears as `[withheld]`. Warnings alone exit 0.

### Compare environment keys

```sh
bcloud env diff .env.example compose.yaml --json
bcloud env diff app.bicep production.bicepparam
```

The first file is the reference. `missing` lists its keys absent from the second file. `extra` lists keys only in the second.
Names are case-sensitive, sorted and counted once. Empty keys and parameters with defaults count as declarations.
Values are never compared or printed. Matching sets exit 0. Differences exit 1.

Use dotenv assignments, top-level Bicep `param` declarations or assignments, or Compose `services.*.environment`
maps and lists in `.yaml`, `.yml` or `.compose` files. Compose keys are the union across services.
The command reads explicit entries only. It does not expand variables, follow `env_file`, or evaluate YAML merges.

### Audit Bicep

The Bicep audit resolves simple top-level `var` and `param` default indirections (cycle-safe up to depth 24, including chained `var` bindings, `var` objects or lists referenced from a `resource`, and direct member-access elements such as `securityRules: [cfg.web]`), scopes resource security rules strictly to `resource` blocks while ignoring `tags` metadata blocks on resources (and non-resource `var`, `param`, `output`, `type`, `module` and `metadata` object literals, while still reporting hardcoded secrets everywhere), and emits a high-severity `bicep-syntax` finding on malformed Bicep files (unbalanced delimiters, unterminated strings or block comments, unclosed interpolations, missing object property values, truncated declarations or unexpected top-level syntax) instead of exiting 0 cleanly. `bcloud bicep audit` exits `1` when any high-severity finding is present; medium and low findings (such as `param-not-secure`, `registry-admin-user`, `plain-ftp`, `network-default-allow` and `*-not-stated`) are reported in stdout and JSON with exit `0`.

The Bicep audit pairs each setting with its name across `slotSetting`. A name ending in `Uri`, `Url` or `Name` alone
does not identify a credential. Literal credentials in `@secure()` outputs still count.
The walk skips `node_modules`, `.git`, `.blood`, `vendor`, `dist`, `build`, `.venv`, `venv`, `target`, `__pycache__`,
`.terraform`, `.next` and `.cache`. An unreadable target fails. Unreadable children count toward `skipped`,
and `skipped_why` lists distinct reasons in JSON and MCP.

The Bicep audit ignores empty values, common placeholders and whole Azure modes such as `ManagedIdentity`,
`SystemAssigned`, `Disabled` and `Enabled`, regardless of case. A mode word in a direct credential field such as
`adminPassword`, a secret app setting or an `@secure()` default still counts as a credential. The audit also reports signed URLs,
connection strings with keys or passwords, and random-looking tokens. `publicNetworkAccess: 'Enabled'` still raises
`public-network-access`.

## Why it does not leak

**SQL is parsed, not searched.** `src/sql_guard.blood` knows a small part of SQL that only reads. Everything else is refused
before a connection is opened: other statements, functions off the allowlist, unknown operators and types, whole rows as
values. PostgreSQL gets a statement written anew from what was understood, so a trick of spelling has nobody to fool.

**A sensitive column may be asked for in one way:** alone, in the outermost select list, where it comes back redacted. In
a filter, a sort key, a cast, a function or a subquery the statement is refused, because `WHERE password LIKE 'a%'` gives a
password away one letter at a time.

**The origin decides, not only the name.** The server tells the table and column behind each output column. PostgreSQL names
a view as the origin of its columns, so `bcloud` also follows views down to their tables. A column without an origin
is redacted, unless it is a number that only `count`, `sum`, `avg`, `min`, `max` or constants went into.

**The session is read only,** and the server has to confirm it. Login is SCRAM-SHA-256 with the server's proof checked, MD5 on
this machine only, or trust. A password is never sent in clear text.

**Errors are ours.** PostgreSQL quotes values in its messages. Only the SQLSTATE comes out.

**Docker uses Engine API 1.44.** The daemon must support that version. A malformed status line returns a Docker error.
Log masking checks every URL in environment values and all Cmd and Entrypoint arguments. It masks raw and percent-decoded passwords, even short ones. Whitespace and quotes end the authority.
An `@` in the path, query or fragment stays outside the password. There is no command line to add an option to, and Docker contexts are not
followed. Environment values never come out. Secrets that a container was given are looked for in its log as they are, so a
log line that prints a password without any hint is clean too.

`DOCKER_HOST` may be a `unix://` socket or `host:port`, alone or behind `tcp://` or `http://`. The host is `localhost`, an IP address
or a DNS name. Every host but this machine has to stand as `host:port` in `allowed_docker_hosts`, and its name is looked up only
after that check. Both Docker TCP and PostgreSQL try resolved addresses in order until one connects.
PostgreSQL buffers incoming frames and reuses the prepared query unless an origin or type lookup replaced it.

**The compiler keeps the limits.** `package.blood` grants no `.Process`, so this program cannot start another one.

Every answer goes through `bsafe.redact` at the end as well.

## Configuration

`bcloud.toml` in the root, see [bcloud.example.toml](bcloud.example.toml). It is the only way to allow another machine. Commands that load configuration (`pg query`, `pg explain`, `pg schema`, `pg analyze`, `pg migrate-check` when `--dsn` is supplied, `docker *`, `verify --mode dry-run|remote`, and `env-audit` when neither `--require` nor `--example` is passed) fail if `bcloud.toml` is broken, has an unknown key or is a link out of the root. Commands that do not consult `bcloud.toml` (`bicep audit`, `env diff`, `pg plan-drift`, offline `pg migrate-check` without `--dsn`, `verify --mode fixture`) do not load it. Whoever may write this file may widen what an agent can reach, so keep it out of the agent's hands.

## MCP

```json
{ "mcpServers": { "bcloud": { "command": "/path/to/bcloud", "args": ["mcp", "--root", "/path/to/project"] } } }
```

The thirteen tools are `bcloud_env_audit`, `bcloud_env_diff`, `bcloud_pg_explain`, `bcloud_pg_query`, `bcloud_pg_schema`, `bcloud_docker_ps`, `bcloud_docker_logs`,
`bcloud_docker_inspect`, `bcloud_bicep_audit`, `bcloud_pg_migrate_check`, `bcloud_pg_analyze`, `bcloud_pg_plan_drift` and `bcloud_verify`. One message has 1 MiB at most.

Pass `a` and `b` to `bcloud_env_diff`. Differences are a successful comparison.
Use `dsn`, `url_env` or `env_file` with optional `key` on query, explain and schema. Migration takes `file` and optional `before`, `sample_json`, `dsn`. Analyze takes `file` and optional `schema`. Drift requires `baseline` and `candidate`. Verify requires `mode`. Omit `target` for the mode default and omit `confirm_remote` for `false`; explicit `null` on `target` or `confirm_remote` is rejected with JSON-RPC `-32602`. Remote mode requires the boolean `true`. Query and explain accept
`params` as an ordered array of strings. Omit it or use `null` for no parameters (`[]`).
Pass one string for `sql` to query. For `bcloud_pg_explain`, pass
a string or an array of SQL strings and optional `warn_seqscan` (default false).

Pass a container name or ID in `container` for inspect and logs. Inspect returns environment names only.
Optional arguments accept `null` for their defaults. `max_rows` defaults to 100 and `tail` to 200.
Both require positive integers. `all` defaults to false and `require` to an empty list.
Tool errors name invalid parameters and return `result.isError: true`. Protocol-level `tools/call` errors (missing or non-string `name`, unknown tool name, non-object `arguments`, or explicit `null` on non-nullable `bcloud_verify` arguments) return a JSON-RPC `-32602` error envelope. A withheld result sets `isError` to true.

## What it cannot do

- **A secret with a harmless name.** A password in a plain table column called `note` is shown, unless it looks random or has a
  known shape. Name such columns in `sensitive_columns`.
- **Numbers tell something.** `count`, `sum` and the rest work on harmless columns and tell about those.
- **More is hidden than needed.** Computed text, dates and view columns are redacted, and so are the text values of
  key-value tables such as `settings(key, value)`.
- **Schema goes by name.** `pg schema` marks sensitive names. It does not follow views; `pg query` does.
- **No TLS.** On an allowed remote host the rows cross the network in the open. Use a tunnel to this machine instead.
- **A socket may be a tunnel.** `bcloud` cannot see where a local port or socket that somebody forwarded leads.
- **Bicep is read, not compiled.** Values that come from modules, parameter files or complex expressions are not followed (simple top-level `var` and `param` default bindings and referenced `var` objects/lists are resolved). Inside `${...}`
  it looks for `listKeys()` and its like in outputs, and for secrets written there. `open-to-internet` needs `access: 'Allow'`
  and `direction: 'Inbound'` (literals or resolved `var`/`param` defaults) next to `sourceAddressPrefix` or `sourceAddressPrefixes`: a rule that takes one of them
  from an unbound parameter is not reported.
- **An `.env` value ends with its line,** unless a quote is open. A backslash at the end belongs to the value, as in
  `WINDIR=C:\demo\`, and does not join the next line to it.
- **Pre-alpha cryptography.** SCRAM uses Blood's unaudited `std.crypto`. The test suite runs on macOS arm64 and Linux x86_64.
  Windows is unsupported.

## Local telemetry

The CLI uses [btelemetry 0.4.0](https://github.com/vilmerfrost/btelemetry/tree/550f76d80d85b262344aac10eccbf5ebeb0be5d8).
Source builds need a C11 compiler for its peak RSS shim. The dependency has
`.Clock`, `.Env`, `.Fs` and FFI access. Each CLI command logs a timestamp,
the tool and a known command name, the project basename, elapsed time, peak RSS,
stdout bytes, estimated tokens and exit code. It omits arguments, full paths and
output content.

MCP mode records one line per tool call. Each line uses a fixed label such as `mcp-env-audit` and counts the complete framed reply. Timing excludes idle time between requests. Handshakes, notifications and server shutdown add no lines.

Run `bloodtools stats --tool bcloud` to read the local log. It defaults to
`$XDG_CACHE_HOME/bloodtools/telemetry.jsonl` or `~/.cache/bloodtools/telemetry.jsonl`.
Set `BLOODTOOLS_TELEMETRY_FILE` to a dedicated file in a trusted directory.
Project names can be sensitive. Set `BLOODTOOLS_TELEMETRY=0` or
`BLOODTOOLS_NO_TELEMETRY=1` to skip recording.

## Develop

```sh
blood check && blood lint && BLOOD_NO_VERDICT_CACHE=1 blood test
blood build --release -o ./bcloud && ./bcloud torture-check --all
bsynth scan --repo . --json
```

Run `blood pkg fetch` before an offline build. The lockfile pins [bsafe 0.4.0](https://github.com/vilmerfrost/bsafe/tree/5909e486fe6172e4fce9e4db148a1c7afb95220c)
and btelemetry 0.4.0 by Git revision. Blood supplies the TOML and YAML parsers.

MIT license.

## Release measurements

Run `env-audit` with JSON output on 128 synthetic settings, each with a 4,096-byte quoted value. Both builds used Blood 0.0.26. Each cell gives the median of seven runs from 2.0.0 to 2.5.0. Wall time includes process launch and the timing utility. Peak RSS comes from `/usr/bin/time -l` on macOS and GNU time on Linux.

| Host | Wall time (ms) | Peak RSS (KiB) |
| --- | ---: | ---: |
| macOS arm64 | 40.322 → 4.726 | 6336 → 6336 |
| Linux x86_64 | 50.714 → 3.960 | 5632 → 5632 |

Blood allocation profiling reported 530.3K allocations before and 5.8K after. Peak RSS stayed flat. Timings depend on host load.
