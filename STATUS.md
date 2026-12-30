# bcloud 2.8.0

Blood 0.0.28 with bsafe 0.4.0 and btelemetry 0.4.0.

- F17 covers migration locks, type changes, payload samples and rolling compatibility. An explicit local DSN enables a catalog check.
- F18 and V04 separate built-in fixtures, network-free planning with a handle receipt and confirmed read-only verification with rollback.
- F20 groups SQL calls, flags likely N+1 queries, explains sequential scans and compares PostgreSQL plans.

See [README.md](README.md) for example inputs, limits, exit codes and MCP arguments.
The release gate includes uncached tests, 18 torture checks with zero leaked bytes, hazard and lint scans, and cold offline runs under one second on macOS arm64 and Linux x86_64.
