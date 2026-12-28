# CLAUDE.md: `bcloud`

1. **Rule #1:** run `blood guide` and `blood show <symbol>` before you write Blood code. Never guess Rust or Zig syntax.
2. Follow [AGENTS.md](AGENTS.md). User guide: [README.md](README.md).
3. **0% Python**, functions at 450 lines or less, `provide { std.sys.Host }` in `src/main.blood` and tests only.
4. **Allowlists only.** Never swap one for a list of forbidden things. No text from outside in an error.
5. **Gate:** `blood check && blood lint && blood test`, then `./bcloud torture-check --all` (`11/11`, `0` bytes leaked), then
   `bsynth scan --repo . --json`.
