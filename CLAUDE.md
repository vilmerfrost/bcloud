# CLAUDE.md: `bcloud` v2.5.2

Build with Blood 0.0.26. Check `bcloud --version`, `bcloud bicep --help` and `bcloud bicep audit . --json` when changing the CLI. Keep usage hints on stderr and machine output on stdout.

The environment auditor unwraps single-line YAML quotes. Empty quoted values fail `--require`.
A quoted `DATABASE_URL` works with `pg --env-file`. Each JSON key keeps its own value, including duplicate keys.

Bicep mode and placeholder exceptions apply only to whole literals. Test each planted credential in isolation.

Use `bcloud pg query --help`, `bcloud docker logs --help` or `bcloud env-audit --help` without a connection. Missing targets, unknown options and repeated flags return 2. An unknown flag or MCP argument is named when it is a plain lowercase word, cut at `=`, so a value is never repeated. With `--json`, usage errors give one hint on stderr and a structured error on stdout.

Global `--root` and `--json` work before or after commands, including `mcp` and `torture-check`.
Valued options accept `--flag=value`. Only `pg query` takes `--max-rows`.

Use Docker API 1.44. Test each URL password source separately in logs, including positional arguments.
Keep MCP inspect read-only and use the CLI field list. Redact the tool document once and mark withheld replies as errors.
Test Bicep metadata, slot settings, secure output literals and `skipped_why` for missing children.
Try all resolved addresses after host checks. Keep PostgreSQL frame limits and re-describe after a catalog query or view lookup replaces the unnamed statement.

1. **Rule #1:** run `blood guide` and `blood show <symbol>` before you write Blood code. Never guess Rust or Zig syntax.
2. Follow [AGENTS.md](AGENTS.md). User guide: [README.md](README.md).
3. **0% Python**, functions at 450 lines or less, `provide { std.sys.Host }` in `src/main.blood` and tests only.
4. **Allowlists only.** Never swap one for a list of forbidden things. No text from outside in an error.
5. **Gate:** `blood check && blood lint && blood test`, then `./bcloud torture-check --all` (`11/11`, `0` bytes leaked), then
   `bsynth scan --repo . --json`.
