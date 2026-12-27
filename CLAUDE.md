# CLAUDE.md — `bview`

1. **Rule #1 (`blood guide` first):** Run `blood guide`, `blood guide std`, `blood guide packages`, `blood guide ffi`, and `blood guide list` BEFORE writing Blood code. Never guess Rust or Zig syntax.
2. **Read repo conventions:** Follow [AGENTS.md](AGENTS.md) and `../bloodtools/skills/blood-engineering/SKILL.md`.
3. **Dogfood local `bloodtools` on `PATH`:** Actively use `bbrain`, `bcomp run --boundary tool-result -- ...`, `bsynth scan --repo . --json`, `bdiff-live`, `bview`, and `bloodtools doctor` during development.
4. **Blood `0.0.25` laws:** Keep new or edited functions `<= 450` lines with minimal `needs` (legacy functions and `src/gen/` exempt; mechanically enforced in `btest`'s torture suite); keep `provide { std.sys.Host }` in `main.blood` and tests only; keep HTML reports `< 950 KB` with inline WebP images and `flex-shrink: 0`.
5. **Shipping gate:** Pass `blood check && blood lint && blood test` (`0` lint findings), `./bview torture-check --all --json` (`36/36`), and `bview doctor --cleanup --json` (zero leaked Chrome processes). Zero PII/private paths; never touch `logo/` or `LICENSE`.
