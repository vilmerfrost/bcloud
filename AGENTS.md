# AGENTS.md: `bcloud` v2.5.2

Build with Blood 0.0.26. Check `bcloud --version`, `bcloud bicep --help` and `bcloud bicep audit . --json` when changing the CLI. Keep usage hints on stderr and machine output on stdout.

The environment auditor unwraps single-line YAML quotes. Empty quoted values fail `--require`.
A quoted `DATABASE_URL` works with `pg --env-file`. Each JSON key keeps its own value, including duplicate keys.

In Bicep, match Azure modes and placeholders as whole literals only. Pair each app setting with its own label.
Keep credential, network and TLS tests separate.

Use `bcloud pg query --help`, `bcloud docker logs --help` or `bcloud env-audit --help` without a connection. Missing targets, unknown options and repeated flags return 2. An unknown flag or MCP argument is named when it is a plain lowercase word, cut at `=`, so a value is never repeated. With `--json`, usage errors give one hint on stderr and a structured error on stdout.

Global `--root` and `--json` work before or after commands, including `mcp` and `torture-check`.
Valued options accept `--flag=value`. Only `pg query` takes `--max-rows`.

Use Docker API 1.44. Test each URL password source separately in logs, including positional arguments.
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
| `src/sql_lex.blood`, `src/sql_guard.blood` | tokens, the grammar that may run, the rules for sensitive columns |
| `src/names.blood` | which names are secret |
| `src/pg_dsn.blood`, `src/pg_wire.blood`, `src/pg_client.blood` | URL and host, frames and login, origins and redaction |
| `src/env_audit.blood`, `src/docker.blood`, `src/bicep.blood` | the other inspectors |
| `src/clean.blood`, `src/config.blood` | the last step before output, `bcloud.toml` |
| `src/app.blood`, `src/cli.blood`, `src/mcp.blood`, `src/main.blood` | commands, command line, MCP, the program |
| `src/mock.blood`, `src/torture.blood` | servers that send secrets, and the 11 checks |

## Rules for changes

- **Allow, never block.** A new function, operator, type, setting or field gets on a list after somebody thought about it.
- **Fail closed.** What has no known origin is redacted, what cannot be read is refused.
- **No text from outside in an error:** not from the server, the URL, the file or the statement.
- A new output gets a planted secret in `src/torture.blood`. Then break the new defence on purpose and see the check fail.
- The user guide is [README.md](README.md). Change it in the same commit.

## `bsafe`

`vendor/bsafe` is commit `bd21c96f58007b7b8d8dda26775241bd849f531b` of `bsafe`, unchanged. This workspace member stays local. Fetch the pinned `btelemetry` dependency before building offline. Never edit the copy. This has to print the tree of that
commit, `89ab9689c6d9bfaeb48a87bf5f506696cbd614f5`:

```sh
git rev-parse HEAD:vendor/bsafe
```

## Before you commit

```sh
blood check && blood lint && blood test
blood build --release -o ./bcloud && ./bcloud torture-check --all   # 11/11, 0 bytes leaked
bsynth scan --repo . --json
```
