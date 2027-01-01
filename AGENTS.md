# AGENTS.md — `bview`

## Rule #1 — ALWAYS Run `blood guide` First
Before writing or editing Blood code, run:
- `blood guide` (core syntax, 5 laws, workflow)
- `blood guide std` (typed stdlib signatures)
- `blood guide packages`, `blood guide ffi`, `blood guide list` (all 16 compiler topics)

Never guess Rust, Zig, or Go syntax.

## Engineering Skill
Read `../bloodtools/skills/blood-engineering/SKILL.md` (or [bloodtools.bloodpkgs.org/docs/](https://bloodtools.bloodpkgs.org/docs/)) for the full Blood `0.0.30` engineering laws and shipping gate.

## Blood `0.0.30` Hard Laws
- Use Blood `0.0.30` (`blood` on `PATH`).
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
- Run `./bview torture-check --all --json` (`56/56` torture checks) after behavioral changes and `bview doctor --cleanup --json` to confirm zero leaked Chrome or daemon processes.
- Use a dedicated `TMPDIR`, `BVIEW_STATE_DIR` and `BVIEW_RUNS_DIR` for lifecycle tests. Preserve startup locks, active jobs and busy sessions. #21 checks automatic recovery after Chrome dies.
- `--only 1,5,41` runs single checks and marks the report `partial`. It is for iteration, never for the shipping gate.
- #41 checks the private Unix socket, its stale recovery and `BVIEW_IPC=tcp` with a loose state file and an aborted daemon. #42 checks `settle_reason`, polling, spinners and steps that remove the waited-for text in a session or a multi-page audit. #43 checks visible map text and navigation-aware clicks. #44 checks network filters. #45 checks race scenarios on a broken, a guarded and an aborting page. #46 checks the evidence card.
- **v1.7.0 checks (`torture_v170.blood`, #47–#52):**
  - #47 checks candidate-vs-control comparison (`--control-url`, `--control-file`, `bview compare`), `new`/`pre_existing`/`fixed` tagging (pre-existing issues never fail a PR!), `--assert-role` + `--scope`, and `per_viewport` counts.
  - #48 checks structured DOMRect `clipping` explanations (`clipped_axis`, `scroll_width > client_width`, `element_rect` vs `parent`/`viewport` `bound_rect`) and clean twin.
  - #49 checks noise classification buckets (`status_0_aborted`, `polling_noise`, `favicon_missing`, `console_warning` pass without false reds; `page_exception` uncaught JS exception + 5xx API error always stay red).
  - #50 checks split timings (`browser_startup_ms > 0` on cold start, `0` on warm reuse; `navigation_ms` vs `app_ready_ms` separated cleanly).
  - #51 checks owned session reuse (`--session-owner`), cross-owner refusal (`session_owner_mismatch`), and selective cleanup (`doctor --cleanup --session-owner ID` preserves other parallel agents' sessions and stops the daemon only at 0 remaining sessions).
  - #52 checks 1-to-1 multiset comparison with distinct IDs (`#row1` vs `#row2`), origin-independent exception comparison across two preview ports, WAI-ARIA `aria-labelledby` > `aria-label` precedence, and `aria-hidden="true"` exclusion.
- **v1.8.0 checks (`torture_v180.blood`, #53–#56):**
  - #53 checks explicit shared-cookie sessions (`--share-session`, `--cookie-jar`, `--persist-jar`) across two requests, strict isolation for unrelated sessions, `bsafe.fence` blocking `.env` jars, zero raw cookie leakage in JSON/logs, and ephemeral jar + `0` Chrome process teardown.
  - #54 checks approved repeated endpoint timings (`bview timing` / `bview bench-endpoint`, `--runs 5 --warmup 1 --handle` with `bsafe.handle.HandleEnvelope`), refusal of unapproved external hosts (`host_not_allowed`), and scoped `--cookie-jar` timing requests.
  - #55 checks offline `bview export-sanitize` (`0` leaked bytes across headers, cookies, JWTs, query params, session IDs, and home paths via `bsafe.redact` + `bsafe.handle.audit_export_envelope`) and `bview mcp-compare` (JSON-RPC unwrapping, volatile/`--ignore-field` filtering, regression exit `1`, malformed/truncated JSON exit `2`, and `< 30 ms` offline timing).
  - #56 checks secret query-parameter (including comma/semicolon and delimiter values) & URL userinfo redaction across all outputs (`url`, `pattern`, `selector`, `summary`, errors, JSON & text, preserving non-secret params), self + ancestor `opacity: 0` / `visibility: collapse` / `[hidden]` / CSS `visibility: visible` override handling in `--wait-text`/`map`/`check`/`compare`, parent `overflow: hidden`/`clip` child clipping in `check`/`compare`, and structured JSON exit-`2` errors for invalid/unknown/duplicate/missing-value/typed CLI flags whenever `--json` is passed (`61/61` unit tests).
- **Headless `bview` QA vs interactive shared browser (`D44`):** use `bview` (hidden headless Chrome) for automated QA, PR candidate-vs-control diffs, a11y, clipping, and parallel `--session-owner` runs; use an interactive shared browser (`preview_*` / visible user tab) only when the user wants to watch/interact live or complete manual login/2FA/CAPTCHA.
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
