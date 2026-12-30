# AGENTS.md — `bview`

## Rule #1 — ALWAYS Run `blood guide` First
Before writing or editing Blood code, run:
- `blood guide` (core syntax, 5 laws, workflow)
- `blood guide std` (typed stdlib signatures)
- `blood guide packages`, `blood guide ffi`, `blood guide list` (all 16 compiler topics)

Never guess Rust, Zig, or Go syntax.

## Engineering Skill
Read `../bloodtools/skills/blood-engineering/SKILL.md` (or [bloodtools.bloodpkgs.org/docs/](https://bloodtools.bloodpkgs.org/docs/)) for the full Blood `0.0.28` engineering laws and shipping gate.

## Blood `0.0.28` Hard Laws
- Use Blood `0.0.28` (`blood` on `PATH`).
- Keep new or edited functions `<= 450` lines with minimal `needs` (convention; only `btest`'s torture suite checks it mechanically, at `<= 500` lines for `fn`/`pub fn` in its own top-level files; prevents cold `--release` OOM).
- Keep `provide { std.sys.Host }` strictly in `main.blood` and `test` blocks — never inside exported library functions.
- Run `blood check && blood lint && blood test` (`0` lint findings) after edits.

## Dogfood Local `bloodtools` (Already on `PATH`)
- `bbrain index --db /tmp/bview.bbrain.db --repo . --json` then `bbrain query --db /tmp/bview.bbrain.db "<symbol or concept>" --json` for `< 5 ms` navigation (`bbrain` expands `~/` via `$HOME` and auto-creates parent dirs)
- `bcomp run -- blood test` to compress verbose test/build output before reading it (compresses by default even in non-TTY agent shells; `--raw`/`--verbatim` for raw; `--boundary tool-result` still supported)
- `bsynth scan --repo . --json` for `< 100 ms` race/lock/crash hazard checks before commit
- `bdiff-live claim-check --files <paths> --repo . --json` when checking parallel worktrees
- `bview check <url> --viewports desktop,iphone15 --a11y --json` to dogfood visual + WCAG 2.1 A11y checks on HTML reports and web outputs
- `bloodtools doctor` to verify toolchain and installed suite health

## Repo-Specific Notes (`bview`)
- Run `./bview torture-check --all --json` (`46/46` torture checks) after behavioral changes and `bview doctor --cleanup --json` to confirm zero leaked Chrome or daemon processes.
- Use a dedicated `TMPDIR`, `BVIEW_STATE_DIR` and `BVIEW_RUNS_DIR` for lifecycle tests. Preserve startup locks, active jobs and busy sessions. #21 checks automatic recovery after Chrome dies.
- `--only 1,5,41` runs single checks and marks the report `partial`. It is for iteration, never for the shipping gate.
- #41 checks the private Unix socket, its stale recovery and `BVIEW_IPC=tcp` with a loose state file and an aborted daemon. #42 checks `settle_reason`, polling, spinners and steps that remove the waited-for text in a session or a multi-page audit. #43 checks visible map text and navigation-aware clicks. #44 checks network filters. #45 checks race scenarios on a broken, a guarded and an aborting page. #46 checks the evidence card.
- A new `DaemonRequest` field must be an `Option`, `str` or `Vec` with `omit_empty`, because an older daemon refuses unknown keys. Add it to `daemon_request_all_fields` and `daemon_cmd_valid_fields`.
- A flag that a command cannot apply must fail (`reject_misplaced_flags`). Never ignore it silently.
- Test fixtures that a real page loads in parallel must answer in parallel (`serve_parallel`). A serial server makes one request wait behind another, and timing checks then flake.
- HTTPS uses `tls.awslc`. `https_tests.blood` checks it against `openssl s_server` with an EC, an RSA, an unknown and a wrong-name certificate. Provide `tls.Disabled` in tests that must not open TLS.
- #40 checks cold startup, cross-site frames, dialogs, actual form submission, action errors, caller paths and screenshot masking. Keep `check --json` exit 1 for failed checks and `bview_fill.press` in the same session checkout as the fill.
- Strict JSON validation: reject unknown keys on MCP tool arguments, daemon JSON requests, and `--steps` objects (listing the exact valid fields), and reject empty required `value` on `press`/`fill`/`type`/`eval`.
- Parallel sessions: each `--session ID` owns its own isolated CDP WebSocket + `BrowserContext` in `daemon.blood`'s concurrent worker pool; only concurrent requests targeting the same `--session ID` return `status: "busy"`.
- Keep headless Chrome invisible (`--headless=new`), isolated per `BrowserContext`, and preserve `BVIEW_OFF=1` exit `78` (`--version` and `doctor` still run).
- Keep portable HTML reports `< 950 KB` with inline WebP data URIs (no relative local image paths) and `flex-shrink: 0` on zoomed lightbox images.
- Click, fill, upload and check failures return recovery JSON (`recovery.blood`): keep `error_code`, `current_url`, `auth_redirected` and `suggested_refs` in every one, and never let a stale ref act on an element with another tag or label.
- For `upload`, check the supplied and resolved names with `bsafe` and verify all files before CDP. Only return redacted basenames. Torture #39 checks native `input` and `change` events, exact CSV text, refs, MCP, steps and rejected requests.
- `--diff-only` (`visual.blood`) must emit zero image bytes on a clean match and at most one WebP (`<= 60 KB`) on a regression.
- Keep the full MCP `tools/list` reply below `6,144 B` including the newline for a one-digit ID. Keep descriptions short. The list may leave out rarely used fields, but `mcp_tool_valid_fields` must accept every listed one.
- Telemetry: `main` records one `btelemetry` event per finished call and counts stdout in `CountedStdio`, so write stdout only through `std.sys.Stdio`. Add a new subcommand to `telemetry_cmd` as a constant and never pass arguments as labels. `cli_telemetry_bview` checks the release binary.
- Never touch `logo/` or `LICENSE`. Stay 100% public-repo safe: zero personal local paths, private IPs, client names, or secrets.

Build with `blood build --release -o bview` before the release test run. The `cli_contract_bview` test exercises that binary when present. It checks `--help` and an unknown flag on every subcommand.
