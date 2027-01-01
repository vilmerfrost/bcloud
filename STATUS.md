# bcloud 2.8.0

Blood 0.0.28 with bsafe 0.4.0 and btelemetry 0.4.0.

- F17 covers migration locks, type changes, payload samples and rolling compatibility. An explicit local DSN enables a catalog check.
- F18 and V04 separate built-in fixtures, network-free planning with a handle receipt and confirmed read-only verification with rollback.
- F20 groups SQL calls, flags likely N+1 queries, explains sequential scans and compares PostgreSQL plans.
- Bicep audit resolves `var`/`param` indirections up to exact depth 24 (including `[cfg.web]` list elements), skips resource `tags` metadata for security rules, diagnoses malformed syntax including missing object property values as `bicep-syntax`, and exits 1 on high-severity findings. MCP `tools/call` returns JSON-RPC `-32602` for invalid tool/argument protocol envelopes and explicit `null` on `bcloud_verify` `target`/`confirm_remote`.

See [README.md](README.md) for example inputs, limits, exit codes and MCP arguments.
The release gate includes `86` uncached tests, `19` torture checks with zero leaked bytes, hazard and lint scans, and cold offline runs under one second on macOS arm64 and Linux x86_64.
