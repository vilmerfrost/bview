# bview Status

**Current Version:** `0.1.0` (Blood `0.0.25`)  
**Scope Completed:** Slice 1 + Slice 2 + Slice 3 + Slice 4 + Slice 4.1 + Slice 5 + Slice 5.1 + Slice 5.2 (Sandbox-Ready Embedded-Thumbnail Human HTML Report + Final Field Hardening) + 32/32 Adversarial Torture Suite

## Completed Capabilities

### Slice 1 — Invisible Multi-Agent Chrome Pool + Pure-Blood CDP + CLI + MCP
- [x] Auto-detection of Chrome/Chromium/Brave/Edge on macOS and Linux (`BVIEW_CHROME_BIN` override) with `<1 s` fail-fast launch diagnostics.
- [x] Single shared background `--headless=new` browser strictly on `127.0.0.1:<ephemeral>` with `0700` isolated `--user-data-dir`.
- [x] Lightweight detached Blood daemon (`bview up`, `bview down`, `bview status`, `bview doctor [--cleanup]`) with idle context TTL reaping, busy-daemon protection, and zero-orphan cleanup.
- [x] Pure-Blood HTTP/1.1 + RFC 6455 WebSocket client + flattened CDP JSON-RPC multiplexer with Chrome monotonic `timestamp` request durations and in-flight tracking.
- [x] Per-session `Target.createBrowserContext` isolation (cookies, `localStorage`, viewport, bounded console & network ring buffers).
- [x] Dedicated stdio JSON-RPC 2.0 MCP server exposing all 20 tools (`bview_discover`, `bview_audit`, `bview_audit_status`, `bview_audit_cancel`, `bview_check`, `bview_map`, `bview_open`, `bview_click`, `bview_fill`, `bview_wait`, `bview_console`, `bview_network`, `bview_sessions`, `bview_close`, `bview_doctor`, `bview_login`, `bview_login_status`, `bview_auth_clone`, `bview_load`, `bview_role_diff`).
- [x] Global kill switch (`BVIEW_OFF=1`) and automatic secret/password redaction across all outputs, logs, and screenshots.

### Slice 2 — Compact Interactive Map + Pure-Blood Geometry & Visual-QA Engine
- [x] Ultra-compact region-grouped interactive map (`bview map`) with stable integer refs (`[1]`, `[2]`, ...), `href` on links, visible text + distinct aria descriptions, `ready`/`status`, and `-98.82%` total-JSON compression.
- [x] Pure-Blood deterministic geometry & visual-QA bug classifier with zero-FP exemptions and per-page deduplicated `grouped_bugs[]`.

### Slice 3 — Safe Stress Tester + Pure-Blood PNG Diff/Annotate + Zero-Knowledge 1Password Blind Login + Live Visual Watcher
- [x] **Pillar 3A (`load.blood`):** Pure-Blood HTTP/1.1 + HTTPS TLS 1.3 (`tls.io`) Keep-Alive virtual-user stress tester (`--mode http` + `--mode browser`), loopback safety lock, signed-in RAM-only cookies, gradual ramp-up, multi-URL scenarios, exact `status_codes`, latency histograms, and automatic circuit breaker.
- [x] **Pillar 3B (`png_diff.blood`):** Pure-Blood PNG decoder/encoder, exact pixel-diff with merged changed-region bounding boxes, dedicated `28 px` top banner strip for page-level flags (`LOAD`, `SLOW`, `ERR`, `NET`) with zero logo overlap, outward-padded (`+3 px`) crimson boxes, grouped non-overlapping 5×7 pixel-font callouts, semantic `<slug>-<vp>.png` + `*-clean.png` pairs, `--full-page`, and solid dark password-box redaction.
- [x] **Pillar 3C (`vault_login.blood`):** Zero-knowledge 1Password blind login (`60 s` Touch ID IPC timeout, strict `0600` allowlist, origin lock, smart submit selection, mandatory login proof, `login-status`, `blind_locked` eval guard, and `<5–10 ms` RAM-only `auth-clone`).
- [x] **Pillar 3D (`watch.blood`):** Live background visual QA watcher (`bview watch`) with `<500 ms` warm cache-bypassed re-checks and atomic `watch_status.json`.

### Slice 4 + 4.1 — Smart Settle, Multi-Viewport Existing Sessions, Whole-Site Audit & Zero-FP Signal
- [x] Real polling async SPA `settle_ms` barrier (`3000–15000 ms`, `>= 250 ms` network quiet window), `STUCK_LOADING` (`critical`) vs `STILL_FETCHING` (`medium`), merged slow-image findings, strict `session_lost` detection, and offline/interstitial `network_error` detection.
- [x] Smarter waits (`--text`, `--gone-text`, `--gone-selector`, `--url-contains`), `--read-only` destructive click guard, compact `grouped_bugs[]` + `0600` `raw_bugs_path` sidecars, and timeout-separated `ok_p50`/`ok_p95`/`ok_p99` percentiles.

### Slice 5 — Complete Production Platform (Waves 1 + 2 + 3, All 45 Field Findings)
- [x] **Wave 1 — Reliability, Real Chrome Timings, Zero Noise & Load 2.0:**
  - Dynamic audit IPC timeout scaling (`pages * runs * viewports`), async background audit jobs (`--async` + `bview audit-status <job_id>` / `bview_audit_status`), page-by-page persistence into `/tmp/bview-runs/<run-id>/` (`0700`/`0600`), and `bview audit --resume <run_dir>` retrying ONLY failed/uncompleted pages.
  - Busy-daemon protection (`busy.json`): concurrent commands receive structured `status: "busy"` (`elapsed_ms`, `active_op`, `progress`, `run_dir`, `still_running: true`) without ever killing or duplicating a busy daemon; `daemon_timeout` includes exact `elapsed_ms`, `still_running`, and `run_dir`; `bview doctor --cleanup` detects and stops zombied/orphaned/stale daemons.
  - Real Chrome CDP monotonic `timestamp` request durations (`unfinished: true` for in-flight), `content_ready_ms` alongside `page_load_ms` (duplicate `load_ms` removed), `slow_requests[]` emitted once per page for ALL requests exceeding `warn_ms`, and cross-page `repeat_slow_apis[]`.
  - `<button>` thumbnail `EMPTY_PLACEHOLDER` detection, CSS `line-clamp` exemption, opt-in `--flag-ellipsis`, `0.3 px` below-fold lazy image edge-case fix (`rect.top >= vh - 1`), `STILL_FETCHING` vs `STUCK_LOADING` separation & `EMPTY_IMAGE` merge, and per-page `page` + `unique_bug_count` grouping (never merging across pages).
  - Load 2.0: HTTP/1.1 + HTTPS TLS 1.3 Keep-Alive connection reuse with separate `avg_connect_ms` & `connections_opened`, gradual `--ramp-ms` (default `min(1000, duration_ms / 3)`), exact `status_codes` map, `active_req_per_sec` & `wall_req_per_sec`, `small_sample_warning` (`< 30` ok) & `near_timeout_warning` (`> 80%` timeout), multi-URL `--urls` scenarios, and JSON + ASCII latency histograms.
- [x] **Wave 2 — Instant `<5 ms` Codebase Discovery (`discover.blood`), Pre-Check Steps, Smarter Map & Clean Files:**
  - `bview discover` + `bview_discover` MCP: pure-Blood `<1 ms` scanner for Vue Router, Nuxt, React Router, Next.js App/Pages, SvelteKit, FastAPI/Flask, Express/Hono/Fastify, Azure Functions, and Next/Nuxt `/api/**` — split into `ui_static[]`, `ui_param[]`, `api_get_safe[]`, and hidden `api_mutating[]` (`--include-mutating`), plus optional live `--crawl` & `:param` auto-resolution (`--param k=v`) and one-shot `bview audit --from-repo DIR --base-url URL`.
  - Pre-check steps (`--steps` / `steps: [...]` on `check` & `audit`: `click`, `fill`, `wait`, `press`, `hover`, optional per-route `url` filter).
  - Upgraded `bview map` (`href`, `ready`, `status`, visible text + aria description, `header`/`sidebar`/`main`/`modal`/`offscreen` regions), upgraded `bview open` (`title`, `http_status`, `final_url`, `ready`, `status`), API+failure-only default `bview network` (`--all-network` for static assets/cache), tightened MCP descriptions (`bview_discover` → `bview_audit`), `28 px` top banner strip on annotated PNGs, semantic `<slug>-<vp>.png` filenames, `bview clean`, and `bview ignore --add`.
- [x] **Wave 3 — Power-User QA Suite (`a11y.blood`, `report.blood`, `geometry.blood`):**
  - `TOUCHING_CONTROLS`, `UNEVEN_SPACING`, and `DUPLICATE_TRUNCATED_LABEL` (exact `Range` binary-search truncated prefix).
  - Pure-Blood WCAG 2.1 contrast ratio (`LOW_CONTRAST`), `CLIPPED_FOCUS_OUTLINE`, `MISSING_A11Y_NAME`, and `SMALL_TARGET` (`--a11y`, enabled in `audit`).
  - Repeat runs (`--runs N`: `median_ms`, `min_ms`, `max_ms`, `content_ready_*`, `samples_ms[]`), multi-role side-by-side comparison (`bview role-diff` / `bview_role_diff`), and self-contained zero-CDN offline HTML report (`--html-report` + auto-generated `<run_dir>/report.html`).

### Slice 5.1 — Report UX Redesign, Live Field Fixes & Signal Precision
- [x] **Compact Interactive `report.html` (`< 150 KB`, `22.5 KB` measured):** Restrained Linear/Vercel hairline UI with 1-click Light/Dark toggle, base origin shown once in header with clean short route paths, human-readable durations (`69 ms`, `4.3 s`, `≥ 12.1 s`, `1m 54s`), relative sibling screenshot links by default + opt-in `--portable-html` (`portable_html: true`) CDP JPEG (`quality: 75`), findings grouped by page alongside clickable thumbnails, and full-screen interactive lightbox (`1 / N` counter, plain-English captions, `←`/`→` arrows + keyboard nav, Clean/Annotated `Space` toggle, viewport switcher).
- [x] **6 Critical Field Fixes:**
  - Async audit propagates authenticated `session_id` via shared CDP browser context (`owns_context: false`), adds login-redirect `auth_lost` tripwire (aborting remaining pages loudly), and adds instant `<100 ms` `bview audit-cancel` / `bview_audit_cancel`.
  - Automatic `mkdir -p` parent directory creation before writing `report.html` and artifacts; explicit error if write fails (never reports a ghost `html_report_path`).
  - Auto-joins `base_url` + relative `/paths` in `urls` and validates every URL upfront (`status: "invalid_url"`, never `network_error`).
  - `bview discover` skips test/spec/stories/fixtures/build directories and `*.test.*`/`*.spec.*`/`test_*.py` files (`0 ms` measured) and extracts generic Python route decorators (`@ui_route`, `@api_route`, `@*_route`, `@obj.route` with `methods=[...]`).
  - Load 2.0 separates `active_req_per_sec` (firing window) from `wall_req_per_sec` (with tail drain) and extends latency histogram buckets to `<=50ms`, `<=100ms`, `<=250ms`, `<=500ms`, `<=1s`, `<=2s`, `<=5s`, `<=10s`, `>10s`.
  - Read-only guard allows pure navigation tabs/links (`role="tab"`, `role="menuitem"`, `role="link"`, `<a href>`, `[aria-selected]`) while blocking mutating action buttons (`Delete`, `Remove`, `Publish`, `Approve`, `Save`, `Submit`, `Pay`, `Charge`, etc.).
- [x] **Signal Precision & Rough Edges:**
  - Eliminated 3 false alarms: floating dropdown/popover `OVERLAP`, same-row/CSS-grid/wrapped-row `UNEVEN_SPACING`, and bordered table/switch-row `TOUCHING_CONTROLS`.
  - Caught 3 missed real bugs: live `.focus({ preventScroll: true })` `CLIPPED_FOCUS_OUTLINE` on `[role="tab"]`/controls inside `overflow: hidden`/`auto` ancestors, button touching adjacent card (`0–2 px` `TOUCHING_CONTROLS`), and `>= 3` sibling placeholder/untagged cards (`DUPLICATE_ITEM_LABEL`).
  - Honest `settle_capped: true` → `ready: false`, `status: "SETTLE_CAPPED"`, `≥ Xs`; human `label` on `grouped_bugs[]`; raised default `settle_ms` (`5000 ms`) & `bview_load` `timeout_ms` (`10000 ms`); MCP `duration_sec`, `auth_clone`, `bview_audit.read_only`; live daemon PID/port/uptime and Chrome child PIDs in `bview doctor`.

### Slice 5.2 — Sandbox-Ready Embedded-Thumbnail Human HTML Report & Final Field Hardening
- [x] **Human-Readable Sandbox-Ready `report.html` (`< 900 KB` WITH Real Embedded Screenshots):**
  - Dynamically-budgeted Chrome CDP JPEG thumbnails (`data:image/jpeg;base64,...`, prioritizing every page's primary viewport first, keeping 2×2 reports ~`110–123 KB` and 16×4 reports strictly `< 900 KB`) with `data-full="./slug-vp.png"` opportunistic full-HD sibling PNG upgrade in `file:`/`http:` browsers — zero broken `<img>` icons in sandboxed HTML previews AND crisp full-HD PNGs in browsers.
  - Plain-English issue titles & descriptions for every internal bug code (`CLIPPED_FOCUS_OUTLINE` → *"Cut-off focus ring"*, `SMALL_TARGET` → *"Button too small to click easily"*, `LOW_CONTRAST` → *"Text hard to read (low contrast)"*, etc.), bold human element labels, collapsed `<details><summary>Technical details</summary>` drawers for raw CSS selectors, and 1-click **`"Copy fix for agent"`** buttons on every row.
  - Fixed viewport column overflow with wrapped flex `.vp-tag` chips (`1280` `1440` `1728` `1920`) and `min-width: 0; overflow-wrap: anywhere` table cells, plus automatic hiding of empty page cards (with a clean `"No <Severity> issues found across N pages"` empty state) when filtering by severity or viewport.
- [x] **7 Field Hardening Fixes:**
  - Expanded `--read-only` guard to also block `Generate`, `Re-run`/`Rerun`, `Sync`, `Invite`, `Request changes`, `Start run`, `Cancel`, `Send`, `Trigger`, `Reset`, `Archive`, `Revoke`, `Promote`, `Deploy`, `Create`, `Run now`, `Retry`, and bulk/mutating labels (`Approve all`, `Delete all`, `Publish all`, etc.) even on `role="tab"`, while preserving pure navigation tabs (`Review & Publish`) and non-mutating `<a href>` nav links.
  - `bview doctor --cleanup` cleanly shuts down live idle `0`-session daemons and their Chrome child processes (`daemon=false, chrome_procs=0`), while skipping busy daemons with active sessions or running audits (`skipped_busy: true`).
  - Proper JSON boolean/string `html_report` parsing in `mcp.blood` (`bview_audit` & `bview_check`) and CLI (`true` → `<run_dir>/report.html`, `false` → disabled, explicit path → creates parent dirs; never writes a literal file named `"true"`).
  - Eliminated `SMALL_TARGET` rounding contradiction (`Math.round` `< 24` check), `CLIPPED_FOCUS_OUTLINE` clearance contradiction (strict `< 2.0 px` gate), and 1px-divider vertical queue/list row `TOUCHING_CONTROLS` false alarms while keeping standalone buttons touching adjacent cards caught at `1280px+` and catching `3×` `<button>` `"Untagged"` image tiles (`DUPLICATE_ITEM_LABEL`).
  - `bview discover` rejects HTTP method names (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `HEAD`, `OPTIONS`) so `"/GET"` is never emitted, and resolves `APIRouter(prefix=...)`, `Blueprint(..., url_prefix=...)`, `app.include_router(..., prefix=...)`, and custom `@*_route` `/api` prefixes across Python files.
  - `bview_login` / `bview login` accepts `url` directly without requiring an existing `session_id` (auto-opens session, navigates, runs blind 1Password login, and returns `session_id` + `logged_in: true`).

## Verification Gate

- `blood check`: PASS (`0` errors)
- `blood lint`: PASS (`0` findings)
- `blood test`: PASS (`15/15` unit tests passing)
- `blood build --release -o ./bview`: PASS (`4.4 MB` native binary)
- `./bview torture-check --all`: PASS (`32/32` real headless Chrome checks in `81,359 ms`, `0` leftover Chrome processes)
- `./bview doctor --cleanup`: PASS (`daemon=false`, `chrome_procs=0`, `0` orphans)
