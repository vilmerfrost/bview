# bview Status

**Current Version:** `0.1.0` (Blood `0.0.25`)  
**Scope Completed:** Slice 1 + Slice 2 + Slice 3 + Slice 4 + Slice 4.1 + 20/20 Adversarial Torture Suite

## Completed Capabilities

### Slice 1 — Invisible Multi-Agent Chrome Pool + Pure-Blood CDP + CLI + MCP
- [x] Auto-detection of Chrome/Chromium/Brave/Edge on macOS and Linux (`BVIEW_CHROME_BIN` override) with `<1 s` fail-fast launch diagnostics.
- [x] Single shared background `--headless=new` browser strictly on `127.0.0.1:<ephemeral>` with `0700` isolated `--user-data-dir`.
- [x] Lightweight detached Blood daemon (`bview up`, `bview down`, `bview status`, `bview doctor` with `pool_state: "running" | "ready_on_demand"`) with idle context TTL reaping and zero-orphan cleanup.
- [x] Pure-Blood HTTP/1.1 + RFC 6455 WebSocket client + flattened CDP JSON-RPC multiplexer with per-request timing and in-flight tracking (`Network.requestWillBeSent` / `loadingFinished` / `loadingFailed`).
- [x] Per-session `Target.createBrowserContext` isolation (cookies, `localStorage`, viewport, bounded console & network ring buffers).
- [x] Dedicated stdio JSON-RPC 2.0 MCP server exposing all 16 tools (`bview_check`, `bview_audit`, `bview_map`, `bview_open`, `bview_click`, `bview_fill`, `bview_wait`, `bview_console`, `bview_network`, `bview_sessions`, `bview_close`, `bview_doctor`, `bview_login`, `bview_login_status`, `bview_auth_clone`, `bview_load`).
- [x] Global kill switch (`BVIEW_OFF=1`) and automatic secret/password redaction across all outputs, logs, and screenshots.

### Slice 2 — Compact Interactive Map + Pure-Blood Geometry & Visual-QA Engine
- [x] Ultra-compact interactive map (`bview map`) with stable integer refs (`[1]`, `[2]`, ...) cached per session for `<5 ms` `--ref` clicks and fills, compact default JSON (omitting `elements[]` unless `--full` / `include_elements: true`) and honest total-JSON `bytes_saved_pct` (`-98.94%`).
- [x] Pure-Blood deterministic geometry & QA bug classifier (`CLIPPED`, `HORIZONTAL_OVERFLOW`, `OVERLAP`, `OCCLUDED`, `BROKEN_IMAGE`, `EMPTY_IMAGE`, `ROW_MISALIGNMENT`, `STUCK_LOADING`, `SLOW_PAGE`, `SLOW_REQUEST`, `ZERO_SIZE_INTERACTIVE`, `CONSOLE_ERROR`, `JS_EXCEPTION`, `HTTP_ERROR`, `NETWORK_FAILED`).
- [x] Zero-false-positive exemptions for `overflow-x: auto|scroll` carousels, `text-overflow: ellipsis` table/list cells, `display: none` hidden nodes, input adornments, open modal dialogs & full-viewport fixed overlays, `1×1`/`<=2px` `sr-only`/`visually-hidden` text, `<= 24×24` custom checkboxes/radios, positioned overlay action buttons on thumbnail cards, and elements scrolled outside ancestor clip rects.
- [x] Grouped deduplication (`grouped_bugs[]`) across repeated list rows and viewports with calibrated severity tiers (`critical` / `high` / `medium` / `low`).

### Slice 3 — Safe Stress Tester + Pure-Blood PNG Diff/Annotate + Zero-Knowledge 1Password Blind Login + Live Visual Watcher
- [x] **Pillar 3A (`load.blood`):** Pure-Blood HTTP/HTTPS TLS 1.3 (`tls.io`) virtual-user stress tester (`--mode http` + `--mode browser`), strict loopback-only safety lock (`--confirm-remote` / `load-allowlist.toml`), `--ignore-status` (default `401`) with explicit `status_401` reporting, signed-in RAM-only `--session <id>` cookie injection (`GET`-only, zeroized), and automatic circuit breaker (`--max-error-pct`, default `15%`).
- [x] **Pillar 3B (`png_diff.blood`):** Pure-Blood PNG decoder/encoder (IHDR/PLTE/tRNS/IDAT/IEND + RFC 1950/1951 zlib + None/Sub/Up/Average/Paeth scanline filters + IEEE CRC32), exact pixel-diff with merged changed-region bounding boxes, outward-padded (`+3 px`) crimson bug boxes, embedded 5×7 bitmap pixel-font callout pills + pointer arrows (`#1 CLIP`, `#2 OVL`, `#3 IMG`, `#4 LOAD`), automatic `*-clean.png` pairs, `--full-page` capture, and solid dark password-box redaction on all screenshots.
- [x] **Pillar 3C (`vault_login.blood`):** Zero-knowledge 1Password blind login (`bview login` + `bview_login` MCP) with strict `0600` allowlist enforcement, live CDP `window.location.origin` verification, smart submit selection (never clicking `"Show password"`), mandatory 4-way login proof (`logged_in: false, reason: "login_not_verified"` + immediate password wipe on failure), automatic post-login stale error clearing, `blind_locked` eval/redaction guard, and `<5 ms` pure-RAM `bview auth-clone`.
- [x] **Pillar 3D (`watch.blood`):** Live background visual QA watcher (`bview watch`) tracking `.vue/.ts/.tsx/.js/.jsx/.css/.html/.svelte` edits, running cache-bypassed warm re-checks in `<500 ms`, and atomically writing `watch_status.json`.

### Slice 4 — Production-Grade QA Hardening, Existing-Session Multi-Viewport Sweeps, Smart Waits, Read-Only Guard & Whole-Site Audit
- [x] Real polling async SPA `settle_ms` barrier (`3000–15000 ms`, `>= 250 ms` network quiet window) with `STUCK_LOADING` (`ready: false, status: "not_ready"`) detection.
- [x] Multi-`viewports` sweeps on existing logged-in sessions (`Emulation.setDeviceMetricsOverride` + layout settle + per-viewport clean & callout-annotated PNGs + original viewport restore).
- [x] Whole-site multi-page × multi-viewport audit (`audit.blood` — `bview audit` + `bview_audit` MCP) with baseline diffing (`new_bugs[]`), ignore patterns, per-page timings, and clean+annotated PNGs.
- [x] Smarter waits (`--text`, `--gone-text`, `--gone-selector`, `--url-contains`) and `--read-only` / `read_only: true` destructive/billing click guard.

### Slice 4.1 — Trust, Zero-FP Signal & Ergonomics Polish (All Field Findings)
- [x] **Touch ID Timeout & `login-status`:** `60,000 ms` daemon IPC timeout (`55 s` `op` timeout) specifically for `login`, plus `bview login-status --session <id>` and MCP `bview_login_status` (`logged_in`, `blind_locked`, `origin`, `url`, `0` secrets exposed).
- [x] **Strict Lost-Session Detection:** Every session-operating command other than `open` checks session presence + live Chrome target liveness and returns `ok: false, status: "session_lost", error_code: "session_lost"` instead of silently spawning `about:blank`.
- [x] **Zero-FP Clipping & Offscreen Lazy Images:** Never flags `CLIPPED` on checkboxes/switches/radios, elements with no visible text, empty `::before`/`::after` click-area expanders, or non-text thumbnail wrappers with `<= 8 px` overflow; skips `EMPTY_IMAGE`/`BROKEN_IMAGE` and settle waits for offscreen `loading="lazy"` / unintersected images (`> 50 px` outside viewport); waits up to `max(1000 ms, settle_ms / 2)` after viewport resize.
- [x] **Offline & Chrome Interstitial Detection:** Detects `chrome-error://` and `ERR_INTERNET_DISCONNECTED` / `ERR_NETWORK_CHANGED` / `ERR_NAME_NOT_RESOLVED` / `ERR_CONNECTION_REFUSED` / `ERR_TIMED_OUT` / `ERR_SSL_*`, returning `ok: false, ready: false, status: "network_error", network_error: "ERR_..."`.
- [x] **Honest Once-Per-Page Timings, Unique Bug Counts & Compact Output:** Reports `page_load_ms` once per page, `resize_settle_ms` per viewport, `settle_ms_used` + `settle_capped`, `unique_bug_count` alongside `total_bug_instances`, compact `grouped_bugs[]` (`< 10 KB`) + `0600` `raw_bugs_path` sidecar by default (`--full-bugs` / `include_raw_bugs: true` to inline `bugs[]`), and unambiguous `status` enum (`pass | visual_bugs | slow_only | not_ready | network_error | session_lost | tool_error`).
- [x] **Load Percentile Separation, Grouped Non-Overlapping Callouts, Clean Network Logs & Optional Placeholders:** Adds `ok_p50_ms`/`ok_p95_ms`/`ok_p99_ms` + `p95_capped`/`p99_capped` in `bview load`; collapses repeating PNG bug callouts into `CLIP x10`/`OVL x4` with collision-avoidance offsets; hides `304`/`fromDiskCache`/`fromPrefetchCache` hits by default (`--all-network`) and truncates `> 120`-char query strings; adds `--detect-placeholders` / `detect_placeholders: true` (`EMPTY_PLACEHOLDER`).

## Verification Gate

- `blood check`: PASS (`0` errors)
- `blood lint`: PASS (`0` findings)
- `blood test`: PASS (`13/13` unit tests passing)
- `blood build --release -o ./bview`: PASS (`3.2 MB` native binary)
- `./bview torture-check --all`: PASS (`20/20` real headless Chrome checks in `47,444 ms`, `0` leftover Chrome processes)
