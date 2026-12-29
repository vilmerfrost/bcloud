# CLAUDE.md: `bcloud` v2.5.1

Build with Blood 0.0.26. Check `bcloud --version`, `bcloud bicep --help` and `bcloud bicep audit . --json` when changing the CLI. Keep usage hints on stderr and machine output on stdout.

The environment auditor scans quoted values in place. Escapes and multibyte values stay private.

Bicep mode and placeholder exceptions apply only to whole literals. Test each planted credential in isolation.

Use `bcloud pg query --help`, `bcloud docker logs --help` or `bcloud env-audit --help` without a connection. Missing targets, unknown options and repeated flags return 2. An unknown flag or MCP argument is named when it is a plain lowercase word, cut at `=`, so a value is never repeated. Usage hints go to stderr, separate from JSON output.

1. **Rule #1:** run `blood guide` and `blood show <symbol>` before you write Blood code. Never guess Rust or Zig syntax.
2. Follow [AGENTS.md](AGENTS.md). User guide: [README.md](README.md).
3. **0% Python**, functions at 450 lines or less, `provide { std.sys.Host }` in `src/main.blood` and tests only.
4. **Allowlists only.** Never swap one for a list of forbidden things. No text from outside in an error.
5. **Gate:** `blood check && blood lint && blood test`, then `./bcloud torture-check --all` (`11/11`, `0` bytes leaked), then
   `bsynth scan --repo . --json`.
