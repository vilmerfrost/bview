# bview Status

**Current Version:** `1.8.0` (Blood `0.0.28`, `bsafe 0.4.0`, `btelemetry 0.4.0`)
**Scope Completed:** Slices 1–5.4 + Wave 2C + v1.6.0 Live QA + v1.7.0 Candidate-vs-Control PR QA & Session Owners + v1.8.0 Shared-Cookie Sessions, Endpoint Timings, Export Sanitizer & Offline MCP Comparison (`56/56` Chrome & offline torture checks)

### 1.8.0

- Explicit, opt-in shared-cookie sessions (`--cookie-jar`, `--share-session`, `--persist-jar`) with `bsafe.fence` path/symlink/`0600`/owner validation, RFC 6265 domain/path scoping, zero raw cookie leakage in JSON/logs, and ephemeral jar teardown.
- Approved repeated endpoint timings (`bview timing` / `bview bench-endpoint`) with loopback-only default host allowlist (`--allow-host`), warmups + timed runs (`min`/`p50`/`p95`/`max`/`mean` ms, status counts, connect/browser vs app split), scoped `--cookie-jar`, and `bsafe.handle.HandleEnvelope` (`--handle`).
- Offline `< 30 ms` `bview export-sanitize` for HAR/JSON browser exports stripping headers, cookies, JWTs, query secrets, session IDs, and personal home paths via `bsafe.redact` + `bsafe.handle.audit_export_envelope`.
- Offline `< 30 ms` `bview mcp-compare` with automatic JSON-RPC `result.content[0].text` unwrapping, volatile + repeatable `--ignore-field` filtering, added/removed/changed + new/fixed error reporting, and exit `2` on malformed/truncated JSON.
- Torture checks `#53–#56` (`56/56` total) with `bsafe 0.4.0` and `btelemetry 0.4.0`, including P0 secret query-parameter (including comma/semicolon values) & URL userinfo redaction across all output fields, P1 computed & ancestor `opacity: 0` / CSS `visibility: visible` override checks in `--wait-text`, P1 parent `overflow: hidden`/`clip` clipping detection in `check`/`compare`, and P1 structured JSON exit-`2` errors for invalid/typed CLI flag values when `--json` is passed.

### 1.7.0

- Candidate-vs-control PR comparison (`--control-url`, `--control-file`, `bview compare`) with 1-to-1 multiset matching, distinct ID preservation, origin-independent exception matching, and `new`/`pre_existing`/`fixed` tagging.
- Role-scoped assertions (`--assert-role`, `--assert-selector`, `--scope`) with WAI-ARIA `aria-labelledby` > `aria-label` precedence and `aria-hidden="true"` exclusion, DOMRect `clipping` bounds/axis, noise classification buckets, split startup/navigation/app-ready timings, and `--session-owner` reuse + selective `doctor --cleanup --session-owner`.
- Torture checks `#47–#52`.

### 1.6.0

- Blood 0.0.28. HTTPS uses `tls.awslc`, checked against a real TLS 1.3 server with valid, unknown and wrong-name certificates.
- Readiness rules (`--wait-text`, `--wait-selector`, `--wait-api`, `--ignore-polling`) and `settle_reason` for pages that poll.
- `bview map` lists visible text. `bview click` waits for the navigation it starts and returns `navigated`.
- `bview network` filters by route, status, method and time. `bview scenario` finds response-order races. `bview report` writes a redacted evidence card.
- The daemon uses a private Unix socket with kernel peer checks. Session setup sends its CDP commands in one write. PNG chunks use a table CRC-32.
- Torture #22 no longer flakes: its fixture answered one connection at a time, so a lazy image waited behind a slow API and was rightly reported as slow.

### 1.5.3

- Cold starts read exactly the Chrome version body. Cross-site frames settle. Busy tabs survive probes and JavaScript dialogs are dismissed and logged.
- Browser actions report rejected input, disabled targets and evaluation errors. Click returns the URL. Wait timeouts identify the condition and URL. Screenshots distinguish `shipping_city` from `user_pin`.
- CLI and MCP resolve paths before IPC. Failed JSON checks exit 1. MCP fill accepts an optional key press. Summary counters default to zero on decode. Blood 0.0.26 requires integer fields to stay present on encode.
- The daemon reaps dead Chrome and exits after 30 idle minutes. Cleanup respects startup locks. Async status and cancellation check the worker identity.

## Completed Capabilities

### Slice 1 — Invisible Multi-Agent Chrome Pool + Pure-Blood CDP + CLI + MCP
- [x] Auto-detection of Chrome/Chromium/Brave/Edge on macOS and Linux (`BVIEW_CHROME_BIN` override) with `<1 s` fail-fast launch diagnostics.
- [x] Single shared background `--headless=new` browser strictly on `127.0.0.1:<ephemeral>` with `0700` isolated `--user-data-dir`.
- [x] Lightweight detached Blood daemon (`bview up`, `bview down`, `bview status`, `bview doctor [--cleanup]`) with idle context TTL reaping, busy-daemon protection, and zero-orphan cleanup.
- [x] Pure-Blood HTTP/1.1 + RFC 6455 WebSocket client + flattened CDP JSON-RPC multiplexer with Chrome monotonic `timestamp` request durations and in-flight tracking.
- [x] Per-session `Target.createBrowserContext` isolation (cookies, `localStorage`, viewport, bounded console & network ring buffers).
- [x] Dedicated stdio JSON-RPC 2.0 MCP server exposing all 23 tools (`bview_discover`, `bview_audit`, `bview_audit_status`, `bview_audit_cancel`, `bview_check`, `bview_map`, `bview_open`, `bview_click`, `bview_fill`, `bview_upload`, `bview_wait`, `bview_console`, `bview_network`, `bview_sessions`, `bview_close`, `bview_doctor`, `bview_scenario`, `bview_report`, `bview_login`, `bview_login_status`, `bview_auth_clone`, `bview_load`, `bview_role_diff`).
- [x] `bview upload` selects one or more local files by CSS or mapped ref. Chrome check #39 reads the filename and exact CSV text after native `input` and `change` events.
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
  - Pre-check steps (`--steps` / `steps: [...]` on `check` & `audit`: `click`, `fill`, `upload`, `type`, `wait`, `press`, `hover`, optional per-route `url` filter).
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

### Slice 5.3 — Lightbox Zoom, Hard `<850 KB` Sharp Report, Bulletproof Ref Clicks & Final 6 Field Fixes
- [x] **Full-Size Zoomable Lightbox & Deduplicated Hard `< 850 KB` Sharp Report (`report.blood`, `audit.blood`, `check.blood`, `daemon.blood`):**
  - Default `"Fit"` view scales cleanly to `width: min(92vw, 1360px); max-height: calc(100vh - 128px); object-fit: contain;` (never a tiny thumbnail in the middle), with lightbox top-bar zoom controls (`−`, `Fit`, `100%`, `150%`, `200%`, `300%`, `+`), click-image `Fit ↔ 200%` toggle, Ctrl/Cmd + scroll wheel zoom, and click-and-drag panning when zoomed in.
  - Auto-captures screenshots (`annotate: "auto"`) whenever `html_report` is enabled (no 0-screenshot HTML reports!), deduplicates embedded data URIs via a single `IMGS[]` table, and enforces a hard `820 KB` budget (`< 850 KB` ceiling): measured **`351,190 B` (`343.0 KB`)** for 16 pages × 4 viewports (`64` full-HD sibling PNG pairs on disk + `16` crisp embedded JPEGs!).
- [x] **Final 6 Agent Field Fixes:**
  - **Bulletproof `ref` clicks & fills:** `bview_map` stamps every mapped DOM element with a unique `data-bview-ref="eN"` attribute and stores full unique `:nth-child` CSS paths + exact bounding-box centers `(cx, cy)`. `bview_click` / `bview_fill` resolve `[data-bview-ref="eN"]` first with `querySelectorAll().length === 1` verification (accepting integer `N` or `"eN"`), never clicking row 1 instead of row N.
  - **Token-gated route exemption for `auth_lost`:** `/invite`, `/accept-invite`, `/reset-password`, `/forgot-password`, `/verify`, `/activate`, `/logout`, `/login`, and `/signin` record `status: "redirected"` without aborting signed-in audits; non-exempt redirects only abort on the first non-exempt route or 2 consecutive non-exempt redirects.
  - **Azure Functions `host.json` `/api` prefix & template-literal rejection:** `bview discover` parses `host.json` `extensions.http.routePrefix` (defaulting to `"/api"`) for Python Azure Functions routes (`@app.route(route=...)`, `@ui_route(...)`) and rejects JS/TS template interpolation artifacts (`${...}`, `$:`, `$`, `}`).
  - **Zero-FP stacked vertical list rows:** Exempts consecutive/sibling rows inside semantic lists (`<li>`, `<tr>`, `[role="row"]`, `[role="listitem"]`) and stacked `>= 3` similar-width `<div>` vertical list rows even when the 1px divider lives on the parent wrapper, while keeping standalone action buttons touching adjacent cards caught.
  - **Deep nested `"Untagged"` / placeholder card caption scan:** Scans visible badge/caption elements (`span`, `div`, `p`, `figcaption`, `small`, `label`, `button` media tiles) for placeholder words (`untagged`, `untitled`, `no label`, `unknown`, `placeholder`, `no image`, `unnamed`) and identical short captions (`2–24` chars) inside `>= 3` media/thumbnail cards, grouping into one `DUPLICATE_ITEM_LABEL` finding (`3× "Untagged"`).
  - **Settle-aware `bview_map`:** Runs `wait_for_page_settle` honoring `settle_ms` before snapshotting already-open sessions and honestly reports `ready: false`, `settle_capped: true`, `status: "SETTLE_CAPPED"` when capped.

### Slice 5.4 — Sharp WebP Embedded Screenshots, Working 150–300% Zoom, Below-Fold `Untagged` + Zero Category-Tag FP, Redirect Card Matching & `::before` Contrast
- [x] **Razor-Sharp WebP Embedded Screenshots + Guaranteed Per-Page Slot (`check.blood`, `audit.blood`, `report.blood`):**
  - Switched all embedded report screenshots from blurry JPEG (`q=62`) to **crisp `WebP` (`data:image/webp;base64,`, `q=82`, full sharp `1280 px` width when within budget)** via single-IPC adaptive Chrome canvas encoding (`encode_webp_within_budget_cdp`).
  - Enforced guaranteed equal per-page slots (`rem_budget / rem_pages` under an `880 KB` hard total HTML cap) so EVERY audited page (including page `17/17` `/products/97000050758`) ALWAYS receives its own embedded WebP (`263,190 B` / `257.0 KB` for 17 pages × 2 viewports; `273,537 B` / `267.1 KB` for 16 pages × 4 viewports).
  - Added subtle sandboxed-preview labeling (`"Full-HD PNGs & all viewports available when opened in browser"`) on non-embedded viewports and Clean toggle when sibling full-HD PNGs cannot load, instead of silently switching tabs to the exact same image.
- [x] **Working Lightbox Zoom (`150%`, `200%`, `300%` Actually Enlarge the Image!):**
  - Added `flex-shrink: 0; max-width: none; max-height: none;` and explicit `width` + `minWidth` pixel sizing on `.lb-stage.is-zoomed img` so `150%`/`200%`/`300%` truly enlarge in flex containers (`1312 px → 3840 px` verified live in Chrome) with smooth drag-to-pan and scrolling.
- [x] **Below-Fold `DUPLICATE_ITEM_LABEL` + Zero Category-Tag False Alarms (`geometry.blood`):**
  - Scans all visible media/thumbnail cards across the full document height (no longer skipping cards below `window.innerHeight`, catching `3× "Untagged"` at `top: 1900 px` on both `1280×800` and `1440×900`).
  - Extracts each card's primary heading title (`h1`–`h6` / strong title text) and only flags `DUPLICATE_ITEM_LABEL` when EITHER the repeated label is a placeholder/untagged word OR the sibling cards do NOT each have distinct primary titles — eliminating false alarms on shared category tags like `"Remote & Fleet"` across `bssh`/`bmerge`/`broute`.
- [x] **Redirect Page Card Matching (`audit.blood`, `report.blood`):**
  - Keyed per-page bugs and `report.html` findings directly to each audited `page_index` (and stamped audited route path + optional `final_url`), guaranteeing `/` → `/overview` summary table rows, detail cards, and lightbox captions always agree on exact issue counts.
- [x] **`::before` / `::after` Pseudo-Element Background Contrast (`a11y.blood`):**
  - When computing an element's effective background color, if the element itself has transparent background (`alpha === 0`), inspects `::after` and `::before` pseudo-elements positioned behind text (`z-index < 0`), eliminating `1.0:1` `LOW_CONTRAST` false alarms on ink-stamp `<mark>` elements with colored `::before` backgrounds (`#E51732`).

### Wave 2C — Self-Healing Action Failures & Zero-Image Visual Baselines
- [x] **Recovery JSON (`recovery.blood`):** failed `click`, `fill`, `upload` and `check` return `error_code`, `current_url`, `auth_redirected` and the top 3 live `suggested_refs` over CLI `--json` and MCP. Recovery keeps existing ref numbers.
- [x] **No silent wrong clicks (`check.blood`):** the path and position fallback of a ref now needs the same tag and label. Before, a stale ref could click whatever had moved into the old position and report success.
- [x] **Correct timeouts (`cdp.blood`):** a CDP call that runs out of time reports `cdp_timeout`. Before, it reported `cdp_closed`.
- [x] **Visual baselines (`visual.blood`):** `--save-baseline DIR`, `--baseline DIR`, `--diff-only` and `--diff-threshold PCT` on `check` and `audit`.
- [x] All top-level functions fit within 450 lines. `append_report_styles` writes the existing CSS and `append_runtime_bugs` adds console and network failures after layout checks.

## Verification Gate

- `blood check`: PASS (`0` errors)
- `blood lint`: PASS (`0` findings)
- `BLOOD_NO_VERDICT_CACHE=1 blood test`: PASS (`61/61` unit tests passing)
- `blood build --release -o ./bview` builds the native binary for the CLI contract tests.
- `./bview torture-check --all` runs `56/56` real headless Chrome + offline checks.
- `./bview doctor --cleanup`: PASS (`daemon=false`, `chrome_procs=0`, `0` orphans)
