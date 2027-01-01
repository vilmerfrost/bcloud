# AGENTS.md: `bcloud` v2.8.0

Build with Blood 0.0.28. Check `bcloud --version`, `bcloud bicep --help` and `bcloud bicep audit . --json` when changing the CLI. Keep usage hints on stderr and machine output on stdout.

The environment auditor unwraps single-line YAML quotes. Empty quotes, `null # note` and comment-only values fail `--require`. Quoted hashes and URL fragments stay intact.
A quoted `DATABASE_URL` works with `pg --env-file`. Each JSON key keeps its own value, including duplicate keys.

In Bicep, match Azure modes and placeholders as whole literals only. Pair each app setting with its own label.
Keep credential, network and TLS tests separate. Resolve simple top-level `var` and `param` default indirections (cycle-safe up to exact depth 24, including direct member-access elements inside resource lists such as `securityRules: [cfg.web]`), scope resource security rules strictly to `resource` blocks while skipping resource `tags` metadata blocks (keeping hardcoded secret checks global and resolving `var` objects/lists referenced by resources), and report malformed Bicep syntax (including missing property values inside object literals) as a high-severity `bicep-syntax` finding with fixed diagnostics and zero raw file text. `bcloud bicep audit` exits 1 on high-severity findings and 0 when only medium/low findings are reported.

For MCP `tools/call`, return a JSON-RPC `-32602` error envelope for missing/non-string/unknown tool `name`, non-object `arguments`, or explicit `null` on `bcloud_verify`'s non-nullable `target` / `confirm_remote` arguments; keep real tool-execution failures as `result.isError: true`. `bcloud.toml` is validated by config-loading commands (`env-audit` without `--require`/`--example`, `pg query`/`explain`/`schema`/`analyze`, `pg migrate-check` when `--dsn` is supplied, `docker *`, and `verify` dry-run/remote); `bicep audit`, `env diff`, `pg plan-drift`, offline `pg migrate-check` without `--dsn`, and `verify --mode fixture` do not load it.

Use `bcloud pg query --help`, `bcloud docker logs --help` or `bcloud env-audit --help` without a connection. Missing targets, unknown options and repeated single-use flags return 2. An unknown flag or MCP argument is named when it is a plain lowercase word, cut at `=`, so a value is never repeated. With `--json`, usage errors give one hint on stderr and a structured error on stdout.

Global `--root` and `--json` work before or after commands, including `mcp` and `torture-check`.
Valued options accept `--flag=value`. Only `pg query` takes `--max-rows`.

For query, explain and schema accept a PostgreSQL URI, a keyword DSN, an environment variable name, `--dsn auto` for btest or `--dsn env` for PGHOST, PGPORT, PGDATABASE and PGUSER. Test `postgresql:///shop?host=/tmp/pg&port=5432` and `host=/tmp/pg dbname=shop`. Connect to the socket in that directory. Check the effective host after parsing. Expose only host, port, database and a reconstructed DSN in JSON target metadata. Keep credentials, options and application names out of receipts.

Keep query and explain on one parser. Allow built-in casts and arrays, JSON operators, DISTINCT ON, AT TIME ZONE, INTERVAL, CASE, COALESCE, NULLIF, FILTER, OVER and LATERAL subqueries. Check each WITH or WITH RECURSIVE body as SELECT or VALUES, including every set arm. Reject writes and unknown calls before connecting. Bind each repeated `--param VALUE` in order with the wire protocol. Reject gaps and mismatches with exit 2. Repeat `--sql` for isolated explains, one connection per statement. MCP uses `dsn`, `params` and a string or array for explain's `sql`. Preserve indexed success and error receipts.

For every JSON operator, restrict the right operand to literal text, an integer, a parameter or an ARRAY of these. Reject computed keys and paths before connection. Check decoded object keys separately from their values, including objects inside arrays. Both PostgreSQL MCP tools that bind parameters treat `params: null` as `[]`.

Keep `pg explain` and `bcloud_pg_explain` on the SQL guard, catalog checks and read-only session.
Use fixed `EXPLAIN (FORMAT JSON)` without ANALYZE. Keep the five plan fields and add a redacted JSON target. With `--warn-seqscan`,
name only relations in the validated query. Keep filters, expressions and rows out of both outputs.
`env diff a b` and `bcloud_env_diff` compare declared names only, including empty declarations.
Keep both files below the root. Report sorted missing and extra keys in b. CLI differences exit 1.

Use Docker API 1.44. Test each URL password source separately, including multiple URLs per argument or environment value.
Stop the authority at whitespace or quotes. Mask raw and decoded passwords, including short ones.
Keep MCP inspect read-only and use the CLI field list. Redact the tool document once and mark withheld replies as errors.
Test Bicep metadata, slot settings, secure output literals and `skipped_why` for missing children.
Try all resolved addresses after host checks. Keep PostgreSQL frame limits and re-describe after a catalog query or view lookup replaces the unnamed statement.

## Rule #1: run `blood guide` first

Before you write or edit Blood code, run `blood guide`, `blood guide std`, `blood guide packages` and `blood guide list`, and
`blood show <symbol>` for every signature you use. Never guess Rust, Zig or Go syntax.

## Laws

- **0% Python.** Blood only, tests and scripts included.
- `provide { std.sys.Host }` stands in `src/main.blood` and in `test` blocks only.
- Functions stay at 450 lines or less. No test fails because of a time under 5000 ms.
- `package.blood` grants no `.Process`. Do not add it.
- No real secrets, personal paths, private hosts, private repository or client names, in tests and docs too. Hosts and other
  targets belong in `bcloud.toml`, not in the code. Addresses in tests come from the ranges for documentation.

## Where things are

| File | Does |
|---|---|
| `src/sql_lex.blood`, `src/sql_guard.blood`, `src/sql_read.blood` | tokens, the grammar that may run, the rules for sensitive columns |
| `src/names.blood` | which names are secret |
| `src/pg_dsn.blood`, `src/pg_wire.blood`, `src/pg_client.blood`, `src/pg_explain.blood` | URL and host, frames and login, origins and redaction |
| `src/env_audit.blood`, `src/env_diff.blood`, `src/docker.blood`, `src/bicep.blood` | the other inspectors |
| `src/clean.blood`, `src/config.blood` | the last step before output, `bcloud.toml` |
| `src/app.blood`, `src/cli.blood`, `src/mcp.blood`, `src/main.blood` | commands, command line, MCP, the program |
| `src/mock.blood`, `src/torture.blood` | servers that send secrets, and the 19 checks |

## Rules for changes

- **Allow, never block.** A new function, operator, type, setting or field gets on a list after somebody thought about it.
- **Fail closed.** What has no known origin is redacted, what cannot be read is refused.
- **No text from outside in an error:** not from the server, the URL, the file or the statement.
- A new output gets a planted secret in `src/torture.blood`. Then break the new defence on purpose and see the check fail.
- The user guide is [README.md](README.md). Change it in the same commit.

## Dependencies

Fetch the Git pins for `bsafe` and `btelemetry` (both 0.4.0) and Blood's `toml` and `yaml` packages with `blood pkg fetch` before working offline.
Keep the manifest and lockfile together. Compile one `bsafe.fence.CompiledFence` per Bicep walk.
Keep pinned file reads and limit each environment file exception to the explicitly requested path.

## Before you commit

```sh
blood check && blood lint && BLOOD_NO_VERDICT_CACHE=1 blood test   # 86 tests
blood build --release -o ./bcloud && ./bcloud torture-check --all   # 19/19, 0 bytes leaked
bsynth scan --repo . --json
```

## Offline analysis and verification

Keep the offline tokenizer separate from execution. Only the SQL guard may authorize a live query.
Use pinned inputs below the root. Keep query literals, call sites, sample values and server-only plan text out of reports.
For migration checks, use local catalog reads only when a DSN is explicit. Never apply DDL.
Keep fixture checks pure and dry runs free of network capabilities. Validate the V04 receipt after redaction.
Require explicit confirmation for remote verification and check rollback before reporting success.
Exercise all thirteen MCP schemas and the CLI. Keep torture checks 16–18 and time the five offline commands in fresh processes with the examples in README.md. Target under one second each.
