<picture>
  <source media="(prefers-color-scheme: dark)" srcset="logo/wordmark-dark.svg">
  <img src="logo/wordmark-light.svg" alt="bview" height="56">
</picture>

bview opens web pages in a hidden headless Chrome and tells a coding agent what looks broken, written in pure [Blood](https://blood-lang.org) (`0.0.25`) with zero Node, zero Playwright, zero ImageMagick, and zero Python. It combines an instant `<5 ms` codebase UI+API route scanner (`bview discover`), region-grouped ultra-compact element maps (`-98.82%` total JSON bytes vs raw DOM with `href`, visible text + aria descriptions, and `ready`/`status`), deterministic visual-QA + spacing + WCAG 2.1 accessibility checks, real Chrome monotonic request timings (`content_ready_ms`, `slow_requests[]`, cross-page `repeat_slow_apis[]`), page-by-page persisted resumable & async whole-site audits (`--async`, `--resume`, `--from-repo`, `--steps`, `--runs N`), side-by-side multi-role permission diffs (`bview role-diff`), zero-CDN offline HTML reports (`report.html`), pure-Blood 5×7 pixel-font callout PNGs with a dedicated `28 px` top banner strip for page-level flags (zero logo overlap!), HTTP/1.1 + HTTPS TLS 1.3 Keep-Alive virtual-user load testing with gradual ramp-up & latency histograms, zero-knowledge 1Password blind login (`60 s` Touch ID IPC timeout + `login-status` + automatic screenshot password masking), and a live background visual QA watcher.

## What it checks

| Bug | Severity | Left alone on purpose |
|---|---|---|
| `STUCK_LOADING`: page blocked by spinner/skeleton/`Loading…` when `settle_ms` expires (`ready: false, status: "not_ready"`) | `critical` | async SPAs that finish within `settle_ms` (`3000–15000 ms`, `>= 250 ms` network quiet) and offscreen `loading="lazy"` images |
| `STILL_FETCHING`: slow in-flight request/image still fetching when `settle_ms` expires (no visible spinner/skeleton; merged with co-occurring `EMPTY_IMAGE`) | `medium` | offscreen lazy images (`rect.top >= vh - 1` below-fold edge case exempted!) |
| `BROKEN_IMAGE` / `EMPTY_IMAGE`: `naturalWidth == 0`, missing/empty `src`, or unpainted `>= 24×24` thumbnail | `critical` | hidden elements (`display: none` / `visibility: hidden`) and below-fold/offscreen lazy images (`rect.top >= vh - 1`) |
| `JS_EXCEPTION` / `HTTP_ERROR (5xx)` / `NETWORK_FAILED` (`status: "network_error"` on Chrome interstitials / offline `ERR_*`) | `critical` | stale pre-login errors (auto-cleared after login & on fresh navigation); static `.js`/`.css`/`.woff2`/`.png` & `304`/cache hits hidden in `network` by default |
| `CLIPPED`: hard-clipped visible text on buttons, badges, pills, or headings | `high` (`low` for opt-in `--flag-ellipsis`) | CSS `line-clamp` (`-webkit-line-clamp`), `text-overflow: ellipsis` (opt-in via `--flag-ellipsis`), checkboxes/switches/radios, empty `::before`/`::after` click-area expanders, non-text thumbnail wrappers (`<= 8 px`), `sr-only`, items scrolled out of ancestor clip rect |
| `HORIZONTAL_OVERFLOW` / `OCCLUDED` / `ZERO_SIZE_INTERACTIVE` | `high` | `overflow-x: auto\|scroll` carousels, open modal dialogs & full-viewport fixed overlays, custom `<= 24×24` checkboxes |
| `OVERLAP` / `ROW_MISALIGNMENT` / `TOUCHING_CONTROLS` / `UNEVEN_SPACING` / `DUPLICATE_TRUNCATED_LABEL` / `EMPTY_PLACEHOLDER` (including `<button>` thumbnails via `--detect-placeholders`) | `medium` | input adornments (`Show`/`x`), custom checkboxes, positioned overlay action buttons over thumbnail cards, explicit button groups (`role="group"|"tablist"`, `.btn-group`), `space-between` headers |
| `LOW_CONTRAST` (WCAG 2.1 `< 4.5:1` normal / `< 3.0:1` large) / `CLIPPED_FOCUS_OUTLINE` / `MISSING_A11Y_NAME` / `SMALL_TARGET` (`< 24×24 px`) (`--a11y`, enabled in `audit`) | `high` / `medium` | disabled controls, elements over CSS `background-image`/gradients, inline text links (`display: inline`), custom checkboxes/radios, negative `outline-offset` inset rings |
| `SLOW_PAGE` / `SLOW_REQUEST` (real Chrome monotonic durations, once per page, ALL requests `> warn_ms`, plus cross-page `repeat_slow_apis[]`) | `medium` | cached `304`/`fromDiskCache` responses |

Every `check` and `audit` report includes an unambiguous `status` enum (`"pass" | "visual_bugs" | "slow_only" | "not_ready" | "network_error" | "session_lost" | "busy" | "tool_error"`), `page_load_ms` + `content_ready_ms`, per-page `unique_bug_count` (never merging bugs from two different pages into one group!), compact `grouped_bugs[]` + `0600` `raw_bugs_path` sidecar by default, and page-by-page persisted run folders under `/tmp/bview-runs/<run-id>/` with an auto-generated zero-CDN offline `report.html`.

## Ground rules

Every version keeps to these invariants:

- Chrome stays strictly headless (`--headless=new`). No window opens, no Dock icon bounces, and nothing steals focus.
- It uses an isolated temporary profile (`0700`), never your personal browser profile, and binds strictly to `127.0.0.1:<ephemeral>`.
- Busy daemon protection: if a daemon PID is alive and executing an operation, concurrent requests receive structured `status: "busy"` (with `elapsed_ms`, `active_op`, `progress`, `run_dir`) — bview NEVER kills an active daemon or spawns a duplicate! `bview doctor --cleanup` cleanly detects and stops orphaned/stale daemons.
- Every logical `--session` gets its own isolated CDP `Target.createBrowserContext`. Calling any session-operating command other than `open` with a missing or closed `--session` returns `ok: false, status: "session_lost", error_code: "session_lost"`.
- `Authorization`, `Bearer`, `Cookie`, `Set-Cookie`, `X-API-Key`, and `input[type=password]` values are redacted across all CLI, MCP, console, and network outputs — and every visible password input box is masked with a solid dark redaction rectangle on all screenshots.
- `bview login` uses a `60,000 ms` daemon IPC timeout for 1Password Touch ID approval, enforces strict `0600` allowlist permissions, verifies live `window.location.origin`, skips `"Show password"`, requires mandatory login proof, zeroizes credential buffers, and sets `blind_locked = true`.
- `bview load` defaults to loopback-only (`localhost`, `127.0.0.1`, `[::1]`), uses HTTP/1.1 + HTTPS TLS 1.3 Keep-Alive connection reuse with separate `avg_connect_ms`, gradual ramp-up (`--ramp-ms`), exact `status_codes` breakdown, `ok_p50`/`ok_p95`/`ok_p99` + `p95_capped`/`p99_capped`, `small_sample_warning` / `near_timeout_warning`, multi-URL scenarios, latency histograms, and automatic circuit breaker (`--max-error-pct`).
- `--read-only` / `read_only: true` refuses clicking destructive/billing/approval buttons.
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
bview audit (<urls-csv> | --from-repo DIR --base-url URL | --resume DIR) [--viewports ...] [--session ID] [--steps JSON] [--runs N] [--async] [--settle-ms N] [--warn-ms N] [--annotate PATH|auto] [--html-report PATH] [--full-page] [--full-bugs] [--detect-placeholders] [--flag-ellipsis] [--baseline PATH] [--ignore PATH] [--json]
bview audit-status <job_id|run_dir> [--json]

# Multi-role permission & UI visibility diff, ignore rule writer & run cleanup
bview role-diff --urls CSV --sessions admin:s1,reviewer:s2,readonly:s3 [--settle-ms N] [--json]
bview ignore --add <pattern> [--kind K] [--page P] [--out PATH] [--json]
bview clean [--older-than-hours N] [--json]

# Pure-Blood PNG pixel-diff & crimson callout annotation
bview diff <a.png|url-a> <b.png|url-b> [--out diff.png] [--viewport desktop|iphone15] [--threshold N] [--settle-ms N] [--json]

# Safe Keep-Alive HTTP/HTTPS + multi-URL + signed-in RAM-cookie virtual-user load testing
bview load (<url> | --urls CSV) [--session ID] [--users N] [--duration-ms N] [--ramp-ms N] [--mode http|browser] [--max-error-pct N] [--ignore-status CSV] [--confirm-remote] [--timeout-ms N] [--json]

# Zero-knowledge 1Password blind login + login-status + <5 ms RAM-only auth cloning
bview login --grant <alias> --session <id> [--config PATH] [--expect-selector CSS] [--json]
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

# Dedicated stdio JSON-RPC 2.0 MCP server (19 tools) & adversarial self-test suite
bview mcp
bview torture-check --all [--json]
```

## Measured numbers

Verified on Apple Silicon macOS with Blood `0.0.25` release build (`4.0 MB` native binary):

- **Instant codebase UI+API route discovery (`bview discover`):** **`0 ms`** (`< 1 ms`) across Vue Router + React Router + Next.js + FastAPI + Azure Functions with `:param` auto-resolution & mutating API protection
- **Honest total JSON token/byte compression:** `69,273 B` SPA DOM → `813 B` region-grouped `bview map` JSON (`-98.82%`), `1,014 B` `bview check` JSON (`-98.53%`)
- **50-user HTTP/1.1 Keep-Alive load test:** **`34,492.0 req/s`**, `p50=1.03 ms`, `p95=1.30 ms`, `p99=1.41 ms`, **`12.9 MB` RSS**; Keep-Alive scenario reused `4` TCP connections for `545` requests across 2 URLs; ramp-up tripped circuit breaker early with exact `502`/`503` breakdown and `small_sample_warning: true`
- **Real Chrome monotonic timings & zero-noise QA:** `content_ready_ms=817 ms` vs `page_load_ms=14 ms`, distinct `slow_requests[]` reported once per page, cross-page `repeat_slow_apis[]`, `<button>` `EMPTY_PLACEHOLDER` caught, CSS `line-clamp` + default `ellipsis` + `0.3 px` below-fold lazy image = `0` FP
- **Resumable & async audits + busy daemon guard:** concurrent command receives `status: "busy"` (`0` duplicate daemons!), page-by-page persistence under `/tmp/bview-runs/<run-id>/`, `--resume` retries ONLY failed page, `--async` + `audit-status` live progress, `doctor --cleanup` stops stale daemons
- **Power QA suite + offline report:** catches `TOUCHING_CONTROLS`, `DUPLICATE_TRUNCATED_LABEL`, `LOW_CONTRAST` (WCAG 2.1), `CLIPPED_FOCUS_OUTLINE`, `MISSING_A11Y_NAME`, `SMALL_TARGET`, `--runs 3` median/min/max, `bview role-diff` across `admin`/`readonly` sessions, and zero-CDN offline `report.html`
- **Adversarial torture suite:** **`26/26 PASS`** (`74,792 ms`), `0` leftover Chrome processes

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
