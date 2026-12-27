<picture>
  <source media="(prefers-color-scheme: dark)" srcset="logo/wordmark-dark.svg">
  <img src="logo/wordmark-light.svg" alt="bview" height="56">
</picture>

bview opens web pages in a hidden headless Chrome and tells a coding agent what looks broken, written in pure [Blood](https://blood-lang.org) (`0.0.25`) with zero Node, zero Playwright, zero ImageMagick, and zero Python. It combines an instant `<5 ms` codebase UI+API route scanner (`bview discover` supporting Vue/Nuxt/React/Next/SvelteKit + FastAPI/Flask/custom Python `@*_route` with router/blueprint `/api` prefix resolution/Express/Hono/Azure Functions while skipping test files), region-grouped ultra-compact element maps (`-98.82%` total JSON bytes vs raw DOM with `href`, visible text + aria descriptions, and `ready`/`status`), deterministic visual-QA + spacing + WCAG 2.1 accessibility checks (including live `.focus()` clipped focus-ring detection), real Chrome monotonic request timings (`content_ready_ms`, `slow_requests[]`, cross-page `repeat_slow_apis[]`), page-by-page persisted resumable & cancellable async whole-site audits (`--async`, `audit-cancel`, `--resume`, `--from-repo`, `--base-url`, `--read-only`, `--require-auth`, `--steps`, `--runs N`), side-by-side multi-role permission diffs (`bview role-diff`), human-readable `<900 KB` sandbox-ready interactive-lightbox HTML reports (`report.html` with dynamically-budgeted embedded JPEG thumbnails + opportunistic full-HD PNG upgrade, plain-English issue titles, collapsed technical details, 1-click `"Copy fix for agent"`, wrapped viewport tags, empty-filter card hiding, and Light/Dark toggle), pure-Blood 5×7 pixel-font callout PNGs with a dedicated `28 px` top banner strip for page-level flags (zero logo overlap!), HTTP/1.1 + HTTPS TLS 1.3 Keep-Alive virtual-user load testing with gradual ramp-up & extended latency histograms, zero-knowledge 1Password blind login (`bview_login` accepting `url` directly with `60 s` Touch ID IPC timeout + `login-status` + automatic screenshot password masking), and a live background visual QA watcher.

## What it checks

| Bug | Severity | Left alone on purpose |
|---|---|---|
| `STUCK_LOADING`: page blocked by spinner/skeleton/`Loading…` when `settle_ms` expires (`ready: false, status: "SETTLE_CAPPED"`) | `critical` | async SPAs that finish within `settle_ms` (default `5000 ms`, max `15000 ms`, `>= 250 ms` network quiet) and offscreen `loading="lazy"` images |
| `STILL_FETCHING`: slow in-flight request/image still fetching when `settle_ms` expires (no visible spinner/skeleton; merged with co-occurring `EMPTY_IMAGE`) | `medium` | offscreen lazy images (`rect.top >= vh - 1` below-fold edge case exempted!) |
| `AUTH_LOST`: authenticated audit redirected to `/login`/`/signin`/`/auth` or landed on a password login form (`status: "auth_lost"`, aborts remaining pages) | `critical` | explicit login routes when auditing `/login` directly |
| `BROKEN_IMAGE` / `EMPTY_IMAGE`: `naturalWidth == 0`, missing/empty `src`, or unpainted `>= 24×24` thumbnail | `critical` | hidden elements (`display: none` / `visibility: hidden`) and below-fold/offscreen lazy images (`rect.top >= vh - 1`) |
| `JS_EXCEPTION` / `HTTP_ERROR (5xx)` / `NETWORK_FAILED` (`status: "network_error"` on Chrome interstitials / offline `ERR_*`) | `critical` | stale pre-login errors (auto-cleared after login & on fresh navigation); static `.js`/`.css`/`.woff2`/`.png` & `304`/cache hits hidden in `network` by default |
| `CLIPPED`: hard-clipped visible text on buttons, badges, pills, or headings | `high` (`low` for opt-in `--flag-ellipsis`) | CSS `line-clamp` (`-webkit-line-clamp`), `text-overflow: ellipsis` (opt-in via `--flag-ellipsis`), checkboxes/switches/radios, empty `::before`/`::after` click-area expanders, non-text thumbnail wrappers (`<= 8 px`), `sr-only`, items scrolled out of ancestor clip rect |
| `HORIZONTAL_OVERFLOW` / `OCCLUDED` / `ZERO_SIZE_INTERACTIVE` | `high` | `overflow-x: auto\|scroll` carousels, open modal dialogs, floating dropdowns/popovers (`role="listbox"|"menu"|"dialog"`, Radix/Floating UI portals), custom `<= 24×24` checkboxes |
| `OVERLAP` / `ROW_MISALIGNMENT` / `TOUCHING_CONTROLS` (including standalone buttons touching adjacent cards `0–2 px` at all desktop widths) / `UNEVEN_SPACING` / `DUPLICATE_TRUNCATED_LABEL` / `DUPLICATE_ITEM_LABEL` (`>= 3` sibling placeholder/untagged or identical-label image tiles including `<button>` tiles) / `EMPTY_PLACEHOLDER` (including `<button>` thumbnails via `--detect-placeholders`) | `medium` | open floating dropdowns/popovers over page content, symmetric CSS grids & wrapped last rows, 1px-divider vertical list/queue rows (`divide-y`/bordered column stacks), bordered table/switch rows, segmented button groups (`role="group"|"tablist"`, `.btn-group`), input adornments (`Show`/`x`), custom checkboxes, positioned overlay action buttons over thumbnail cards, `space-between` headers |
| `LOW_CONTRAST` (WCAG 2.1 `< 4.5:1` normal / `< 3.0:1` large) / `CLIPPED_FOCUS_OUTLINE` (live `.focus({ preventScroll: true })` outline & `box-shadow` check with strict `< 2.0 px` clearance) / `MISSING_A11Y_NAME` / `SMALL_TARGET` (rounded `< 24×24 px`) (`--a11y`, enabled in `audit`) | `high` / `medium` | disabled controls, elements over CSS `background-image`/gradients, inline text links (`display: inline`), custom checkboxes/radios, negative `outline-offset` inset rings |
| `SLOW_PAGE` / `SLOW_REQUEST` (real Chrome monotonic durations, once per page, ALL requests `> warn_ms`, plus cross-page `repeat_slow_apis[]`) | `medium` | cached `304`/`fromDiskCache` responses |

Every `check` and `audit` report includes an unambiguous `status` enum (`"pass" | "visual_bugs" | "slow_only" | "SETTLE_CAPPED" | "not_ready" | "auth_lost" | "invalid_url" | "network_error" | "session_lost" | "busy" | "tool_error"`), `page_load_ms` + `content_ready_ms`, per-page `unique_bug_count` (never merging bugs from two different pages into one group!), compact `grouped_bugs[]` with human-readable `label` + `0600` `raw_bugs_path` sidecar by default, and page-by-page persisted run folders under `/tmp/bview-runs/<run-id>/` with an auto-generated human-readable (`<900 KB`) sandbox-ready interactive-lightbox `report.html`.

## Ground rules

Every version keeps to these invariants:

- Chrome stays strictly headless (`--headless=new`). No window opens, no Dock icon bounces, and nothing steals focus.
- It uses an isolated temporary profile (`0700`), never your personal browser profile, and binds strictly to `127.0.0.1:<ephemeral>`.
- Busy daemon protection: if a daemon PID is alive and executing an operation, concurrent requests receive structured `status: "busy"` (with `elapsed_ms`, `active_op`, `progress`, `run_dir`) — bview NEVER kills an active daemon or spawns a duplicate! `bview doctor --cleanup` cleanly stops orphaned/stale daemons AND idle `0`-session daemons (leaving `daemon=false, chrome_procs=0`), while keeping busy daemons with active sessions or running audits alive (`skipped_busy: true`).
- Every logical `--session` gets its own isolated CDP `Target.createBrowserContext`. Calling any session-operating command other than `open` (or `login` with `url`) with a missing or closed `--session` returns `ok: false, status: "session_lost", error_code: "session_lost"`.
- `Authorization`, `Bearer`, `Cookie`, `Set-Cookie`, `X-API-Key`, and `input[type=password]` values are redacted across all CLI, MCP, console, and network outputs — and every visible password input box is masked with a solid dark redaction rectangle on all screenshots.
- `bview login` accepts `--url` / `url` directly (auto-opening a session if needed), uses a `60,000 ms` daemon IPC timeout for 1Password Touch ID approval, enforces strict `0600` allowlist permissions, verifies live `window.location.origin`, skips `"Show password"`, requires mandatory login proof, zeroizes credential buffers, and sets `blind_locked = true`.
- `bview load` defaults to loopback-only (`localhost`, `127.0.0.1`, `[::1]`), uses HTTP/1.1 + HTTPS TLS 1.3 Keep-Alive connection reuse with separate `avg_connect_ms`, gradual ramp-up (`--ramp-ms`), exact `status_codes` breakdown, `ok_p50`/`ok_p95`/`ok_p99` + `p95_capped`/`p99_capped`, `small_sample_warning` / `near_timeout_warning`, multi-URL scenarios, latency histograms, and automatic circuit breaker (`--max-error-pct`).
- `--read-only` / `read_only: true` refuses clicking mutating/destructive action controls (`Delete`, `Remove`, `Publish`, `Approve`, `Save`, `Submit`, `Pay`, `Charge`, `Generate`, `Re-run`/`Rerun`, `Sync`, `Invite`, `Request changes`, `Start run`, `Cancel`, `Send`, `Trigger`, `Reset`, `Archive`, `Revoke`, `Promote`, `Deploy`, `Create`, `Run now`, `Retry`) and bulk mutating controls (`Approve all`, `Delete all`, `Publish all`, etc.) even when marked `role="tab"`, while allowing pure navigation tabs (`Review & Publish`) and non-mutating `<a href>` nav links.
- `BVIEW_OFF=1` acts as an instant kill switch (`exit 78` in CLI, `{"bypassed":true}` in MCP, `0` Chrome spawns).

## Commands

```sh
# Pool lifecycle & orphan cleanup
bview up | down | status | doctor [--cleanup] [--json]

# Instant (<5ms) codebase UI+API route discovery (Vue/Nuxt/React/Next/SvelteKit + FastAPI/Express/Hono/Azure)
bview discover [DIR] [--base-url URL] [--session ID] [--include-mutating] [--crawl] [--param k=v] [--json]

# Navigation, upgraded region-grouped map, single-page check & whole-site resumable/async audit
bview open <url> [--session ID] [--viewport desktop|iphone15|WxH] [--read-only] [--settle-ms N] [--json]
bview nav <url> [--session ID] [--read-only] [--settle-ms N] [--json]
bview map [<url>] [--session ID] [--viewport ...] [--full] [--settle-ms N] [--json]
bview check [<url>] [--session ID] [--viewports ...] [--steps JSON] [--runs N] [--a11y] [--settle-ms N] [--warn-ms N] [--annotate out.png] [--full-page] [--full-bugs] [--detect-placeholders] [--flag-ellipsis] [--clear-errors] [--json]
bview audit (<urls-csv> | --from-repo DIR --base-url URL | --resume DIR) [--base-url URL] [--viewports ...] [--session ID] [--read-only] [--require-auth] [--steps JSON] [--runs N] [--async] [--settle-ms N] [--warn-ms N] [--annotate PATH|auto] [--html-report PATH] [--portable-html] [--full-page] [--full-bugs] [--detect-placeholders] [--flag-ellipsis] [--baseline PATH] [--ignore PATH] [--json]
bview audit-status <job_id|run_dir> [--json]
bview audit-cancel <job_id|run_dir> [--json]

# Multi-role permission & UI visibility diff, ignore rule writer & run cleanup
bview role-diff --urls CSV --sessions admin:s1,reviewer:s2,readonly:s3 [--settle-ms N] [--json]
bview ignore --add <pattern> [--kind K] [--page P] [--out PATH] [--json]
bview clean [--older-than-hours N] [--json]

# Pure-Blood PNG pixel-diff & crimson callout annotation
bview diff <a.png|url-a> <b.png|url-b> [--out diff.png] [--viewport desktop|iphone15] [--threshold N] [--settle-ms N] [--json]

# Safe Keep-Alive HTTP/HTTPS + multi-URL + signed-in RAM-cookie virtual-user load testing
bview load (<url> | --urls CSV) [--session ID] [--users N] [--duration-ms N] [--ramp-ms N] [--mode http|browser] [--max-error-pct N] [--ignore-status CSV] [--confirm-remote] [--timeout-ms N] [--json]

# Zero-knowledge 1Password blind login (pass --url directly or reuse --session) + login-status + <5 ms RAM-only auth cloning
bview login --grant <alias> [--session <id>] [--url <url>] [--config PATH] [--expect-selector CSS] [--json]
bview login-status --session <id> [--json]
bview auth-clone --from <src_session> --to <dst1,dst2,...> [--json]

# Live background visual QA watcher & interactive actions
bview watch <url> --dir <path> [--viewports desktop,iphone15] [--status-file PATH] [--debounce-ms N] [--once] [--json]
bview click <selector> | --ref <N> [--session ID] [--read-only] [--json]
bview fill (<selector> | --ref <N>) <value> [--session ID] [--json]
bview type <text> [--session ID] [--json]
bview press <key> [--session ID] [--json]
bview wait [<selector-or-ms>] [--text STR] [--gone-text STR] [--gone-selector CSS] [--url-contains STR] [--session ID] [--timeout-ms N] [--json]
bview eval <js> [--session ID] [--json]
bview console [--session ID] [--json]
bview network [--session ID] [--all-network] [--json]
bview screenshot <out.png> [--session ID] [--viewport ...] [--full-page] [--settle-ms N] [--json]
bview sessions [--json]
bview close <session_id> [--json]

# Dedicated stdio JSON-RPC 2.0 MCP server (20 tools) & adversarial self-test suite
bview mcp
bview torture-check --all [--json]
```

## Measured numbers

Verified on Apple Silicon macOS with Blood `0.0.25` release build (`4.4 MB` native binary):

- **Sandbox-ready human-readable `report.html`:** **`109.9 KB`–`122.6 KB`** (`109,851 B`–`122,599 B` for 2 pages × 2 viewports, dynamically budgeted `< 900 KB` even for 16 pages × 4 viewports) with embedded `data:image/jpeg;base64,...` thumbnails (zero broken `<img>` icons in sandboxed HTML previews!) + opportunistic full-HD sibling PNG upgrade in browsers, plain-English issue titles & descriptions, collapsed `<details>` technical selectors, 1-click `"Copy fix for agent"`, wrapped viewport tags (`1280` `1440` `1728` `1920`), empty-filter page card hiding, Light/Dark toggle, and full-screen interactive lightbox
- **Instant codebase UI+API route discovery (`bview discover`):** **`0–2 ms`** (`< 5 ms`) across Vue Router + React Router + Next.js + FastAPI/Flask (`APIRouter`/`Blueprint`/`include_router` `/api` prefix resolution) + custom Python `@ui_route`/`@api_route` + Azure Functions, rejecting bogus HTTP method routes (`"/GET"`) and skipping `*.test.*`/`*.spec.*`/`test_*.py`
- **Honest total JSON token/byte compression:** `69,273 B` SPA DOM → `813 B` region-grouped `bview map` JSON (`-98.82%`), `1,039 B` `bview check` JSON (`-98.50%`)
- **50-user HTTP/1.1 Keep-Alive load test:** **`35,590.0 req/s`**, `p50=1.00 ms`, `p95=1.25 ms`, `p99=1.41 ms`, **`12.7 MB` RSS**; Keep-Alive reused `4` TCP connections for `494` requests across 2 URLs; distinct `active_req_per_sec` vs `wall_req_per_sec` on slow tails + 9 extended latency histogram buckets (`<=50ms`..`>10s`)
- **Async auth audits, cancellation & lifecycle cleanup:** `--async` preserves authenticated `session_id` via shared CDP browser context, login-redirect tripwire aborts loudly with `status: "auth_lost"`, `bview audit-cancel` stops active jobs in `81 ms`, `bview_login` accepts `url` directly with zero friction, and `bview doctor --cleanup` stops idle `0`-session daemons (`daemon=false, chrome_procs=0`) while skipping busy daemons (`skipped_busy: true`)
- **Signal precision & expanded read-only guard:** `0` false alarms on `23.98px` rounded targets, `>= 2px` focus clearance, `1px`-divider vertical list rows, open `role="listbox"` dropdowns, uniform CSS grids, and bordered switch rows; catches live `.focus()` cut-off focus rings, standalone buttons touching adjacent cards at `1280px+`, and `3×` `<button>` `"Untagged"` image tiles (`DUPLICATE_ITEM_LABEL`)
- **Adversarial torture suite:** **`32/32 PASS`** (`81,359 ms`), `0` leftover Chrome processes

See [DESIGN.md](DESIGN.md), [BENCHMARKS.md](BENCHMARKS.md), and [STATUS.md](STATUS.md) for architecture and full measurements.

## Build & Verify

```sh
blood check
blood lint
blood test
blood build --release -o ./bview   # requires Blood 0.0.25
./bview doctor --json
./bview torture-check --all
```

## License

[MIT](LICENSE)
