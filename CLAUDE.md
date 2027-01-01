# CLAUDE.md: `bcloud` v2.8.0

Build with Blood 0.0.30. Check `bcloud --version`, `bcloud bicep --help` and `bcloud bicep audit . --json` when changing the CLI. Keep usage hints on stderr and machine output on stdout.

The environment auditor unwraps single-line YAML quotes. Empty quotes, `null # note` and comment-only values fail `--require`. Quoted hashes and URL fragments stay intact.
A quoted `DATABASE_URL` works with `pg --env-file`. Each JSON key keeps its own value, including duplicate keys.

Bicep mode and placeholder exceptions apply only to whole literals. Test each planted credential in isolation. Resolve simple top-level `var` and `param` default indirections (cycle-safe up to exact depth 24, including member-access elements inside resource lists like `securityRules: [cfg.web]`), scope resource security rules strictly to `resource` blocks while ignoring resource `tags` metadata blocks (keeping hardcoded secret detection global), and emit `bicep-syntax` on malformed Bicep syntax (including missing object property values). `bcloud bicep audit` exits 1 on high-severity findings (0 on medium/low only). MCP `tools/call` returns JSON-RPC `-32602` on missing/non-string/unknown tool `name`, non-object `arguments`, or explicit `null` on `bcloud_verify` `target`/`confirm_remote`.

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

1. **Rule #1:** run `blood guide` and `blood show <symbol>` before you write Blood code. Never guess Rust or Zig syntax.
2. Follow [AGENTS.md](AGENTS.md). User guide: [README.md](README.md).
3. **0% Python**, functions at 450 lines or less, `provide { std.sys.Host }` in `src/main.blood` and tests only.
4. **Allowlists only.** Never swap one for a list of forbidden things. No text from outside in an error.
5. **Gate:** `blood check && blood lint && BLOOD_NO_VERDICT_CACHE=1 blood test` (`86` tests), then `./bcloud torture-check --all` (`19/19`, `0` bytes leaked), then
   `bsynth scan --repo . --json`.

## Offline analysis and verification

Keep the offline tokenizer separate from execution. Only the SQL guard may authorize a live query.
Use pinned inputs below the root. Keep query literals, call sites, sample values and server-only plan text out of reports.
For migration checks, use local catalog reads only when a DSN is explicit. Never apply DDL.
Keep fixture checks pure and dry runs free of network capabilities. Validate the V04 receipt after redaction.
Require explicit confirmation for remote verification and check rollback before reporting success.
Exercise all thirteen MCP schemas and the CLI. Keep torture checks 16–18 and time the five offline commands in fresh processes with the examples in README.md. Target under one second each.
