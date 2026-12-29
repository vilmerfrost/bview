# CLAUDE.md — `bview`

1. **Rule #1 (`blood guide` first):** Run `blood guide`, `blood guide std`, `blood guide packages`, `blood guide ffi`, and `blood guide list` BEFORE writing Blood code. Never guess Rust or Zig syntax.
2. **Read repo conventions:** Follow [AGENTS.md](AGENTS.md) and `../bloodtools/skills/blood-engineering/SKILL.md`.
3. **Dogfood local `bloodtools` on `PATH`:** Actively use `bbrain`, `bcomp run -- ...` (compresses by default even in non-TTY shells; `--raw`/`--verbatim` for raw), `bsynth scan --repo . --json`, `bdiff-live`, `bview`, and `bloodtools doctor` during development.
4. **Blood `0.0.26` laws:** Keep new or edited functions `<= 450` lines with minimal `needs` (convention; only `btest`'s torture suite checks it mechanically, at `<= 500` lines for `fn`/`pub fn` in its own top-level files); keep `provide { std.sys.Host }` in `main.blood` and tests only; keep HTML reports `< 950 KB` with inline WebP images and `flex-shrink: 0`.
5. **Shipping gate:** Pass `blood check && blood lint && blood test` (`0` lint findings), `./bview torture-check --all --json` (`39/39`), and `bview doctor --cleanup --json` (zero leaked Chrome processes). Zero PII/private paths; never touch `logo/` or `LICENSE`.
6. **File uploads in 1.5.2** use `DOM.setFileInputFiles` for CLI, daemon, `bview_upload` and `--steps`. Keep the `bsafe` path checks, basename-only replies, and Chrome event checks in #39.
