<picture>
  <source media="(prefers-color-scheme: dark)" srcset="logo/wordmark-dark.svg">
  <img src="logo/wordmark-light.svg" alt="bview" height="56">
</picture>

## Version 1.8.0

- **Explicit shared-cookie sessions (`--cookie-jar`, `--share-session`, `--persist-jar`).** Opt-in scoped cookie reuse across requests (`open`, `nav`, `check`, `map`, `timing`) with strict `bsafe.fence` path/symlink/0600/owner validation and RFC 6265 domain/path scoping — unrelated sessions never share cookies implicitly. JSON receipts expose only `cookie_count` and `domains` (zero raw cookie or `Set-Cookie` leakage), and ephemeral jars are automatically removed on teardown unless `--persist-jar` is explicitly passed.
- **Approved repeated endpoint timings (`bview timing` / `bview bench-endpoint`).** Runs `K` warmups (`--warmup`, default `1`) + `N` timed HTTP/HTTPS or browser fetches (`--runs`, default `5`), reporting `min`, `p50`, `p95`, `max`, `mean` ms, HTTP status counts, split connect/browser vs app response time, optional scoped `--cookie-jar`, and a verified `bsafe.handle.HandleEnvelope` receipt (`--handle`). Defaults strictly to loopback (`localhost`/`127.0.0.1`/`::1`) and refuses unapproved external hosts unless explicitly allowlisted via `--allow-host HOST`.
- **Offline share-safe browser export sanitizer (`bview export-sanitize`).** `< 30 ms` pure-Blood offline sanitizer (0 Chrome spawns) for browser JSON and HAR exports (`-o <output>` / `--json`). Strips `Authorization`, `Cookie`, `Set-Cookie`, `X-Api-Key`, `X-Auth-*`, Bearer/JWT tokens, query-string secrets (`?token=`, `?api_key=`, `?password=`), session IDs, and personal local home paths (`/Users/...`, `/home/...`) via `bsafe.redact` + `bsafe.handle.audit_export_envelope`, returning a `redacted_fields_count` receipt with zero leaked bytes.
- **Offline MCP & API response comparison (`bview mcp-compare`).** `< 30 ms` pure-Blood offline structural diff (0 Chrome spawns) of two saved browser/MCP JSON payloads. Automatically unwraps JSON-RPC 2.0 `result.content[0].text`, ignores volatile fields (`timestamp`, `elapsed_ms`, `session_id`, `port`, plus repeatable `--ignore-field`), reports exact added/removed/changed fields + new vs fixed errors, and exits `0` when equivalent, `1` when regressed, and `2` on truncated or malformed JSON.
- **Wave 1 shared libraries:** Pinned `bsafe 0.4.0` and `btelemetry 0.4.0`, preserving all 52 prior live Chrome torture checks and adding checks `#53–#56` (`56/56`, `61/61` unit tests), including query-secret (with `,`/`;`/`)`/`'`/`]`/`}` values) & userinfo redaction across all outputs, self + ancestor `opacity: 0` & CSS `visibility: visible` override checks in `--wait-text`/`map`/`check`/`compare`, parent `overflow: hidden`/`clip` child clipping detection in `check`/`compare`, and structured JSON exit-`2` errors for invalid/typed CLI flags with `--json`.

## Version 1.7.0

- **Candidate-vs-control PR comparison (`--control-url`, `--control-file`, `bview compare`).** Compares layout, DOMRect clipping, WCAG a11y, console, and network findings between control (base) and candidate (PR), tagging every finding **`new`**, **`pre_existing`**, or **`fixed`**. Pre-existing control issues never fail a PR verdict (`ok: true`, exit `0` when `new_count == 0`).
- **Role-scoped assertions & DOMRect clipping explanations.** Use repeatable `--assert-role <role>[:<name>]`, `--assert-selector <css>`, and `--scope <css>` to verify UI contracts inside a target region. Every `CLIPPED` and `HORIZONTAL_OVERFLOW` finding includes structured `clipping` bounds (`selector`, `clipped_axis` `x`/`y`/`xy`, `scroll_width > client_width`, `element_rect` vs `parent`/`viewport` `bound_rect`).
- **Compact per-viewport verdict counts (`per_viewport`).** Every `check`/`compare` emits crisp per-viewport counts (`new`, `pre_existing`, `fixed`, `a11y`, `overflow`, `console_errors`, `network_errors`) in JSON and 5-line human output.
- **Honest noise classification buckets.** Network and console events classify into `status_0_aborted` (navigation/polling cancel), `polling_noise`, `favicon_missing` (`/favicon.ico` 404), `console_warning`, and `page_exception` (true uncaught JS exceptions and 5xx API errors — always red!).
- **Split startup vs app timings.** Reports `browser_startup_ms` (`> 0` on cold Chrome launch, `0` on warm pool reuse) separately from `navigation_ms` and `app_ready_ms`, so cold browser startup is never misread as slow app latency.
- **Owned sessions & selective cleanup (`--session-owner`).** Tag sessions with `--session-owner <id>` for safe parallel-agent reuse without colliding on `"default"` or hijacking another agent's session (`session_owner_mismatch`). `bview doctor --cleanup --session-owner <id>` reaps only that owner's sessions and keeps other parallel agents' browsers alive, stopping the daemon only when zero sessions remain across all owners.
- **Headless `bview` QA vs interactive shared browser rules (`D44`):**
  - Use **`bview`** (hidden headless Chrome, isolated per `BrowserContext`) for automated UI/a11y QA, PR candidate-vs-control diffs, clipping/DOMRect checks, noise-classified triage, load tests, and parallel CI/agent runs.
  - Use an **interactive shared browser** (e.g. `preview_*` or a user-visible tab) only when the user explicitly asks to view/interact with a live page, complete manual login/2FA/CAPTCHA, or debug together visually.

## Version 1.6.0

- **Polling pages can be ready.** `--ignore-polling`, `--wait-text`, `--wait-selector` and `--wait-api` say what "ready" means for your app. See [Pages that never go quiet](#pages-that-never-go-quiet).
- **`bview map` shows visible text**: headings, status lines, codes, labels and short values, after the element refs.
- **`bview click` waits for the navigation it starts** and returns the new `url` with `navigated`.
- **`bview network` filters** by route, status, method and time window.
- **`bview scenario` finds race conditions** by releasing held API responses in every order. See [Race conditions](#race-conditions).
- **`bview report` writes one redacted Markdown evidence card.** See [Evidence cards](#evidence-cards).
- **The daemon listens on a private Unix socket** instead of a TCP port. The kernel checks the user on both ends. `BVIEW_IPC=tcp` brings back loopback TCP.
- **HTTPS load tests use AWS-LC**, linked statically. No system OpenSSL is needed at run time. With `--urls`, each HTTPS host gets its own client for SNI and certificate verification.

**After an upgrade from 1.5.x**, run `bview down` once when no session is in use, and restart MCP clients. A 1.5.x daemon keeps working for the old commands, but it refuses the new options and names that fix.

## Start here

Start with `bview check http://127.0.0.1:8080/ --a11y --json`. A check needs a URL or an existing session. Use `bview check --help` for options. The CLI validates targets before it starts a browser.

**Scripts:** `check --json` exits 1 when the report has `ok:false`. Capture stdout on failure to keep the report. Relative paths in CLI and MCP requests start in the caller's working directory, including screenshots, audit sources, resumes, ignore files and reports.

- `click` returns the resulting `url` and `navigated`, and refuses disabled controls. A timed-out `wait` names the unmet condition and URL.
- `press` sends character text and Enter submits forms. Unknown keys, a rejected fill, typing without editable focus and JavaScript exceptions fail the action. MCP `bview_fill` accepts `{"selector":"#search","value":"example","press":"Enter"}` to fill and submit in one call.
- Chrome dialogs are dismissed and logged in `console`. A busy page keeps its session. The daemon exits when Chrome dies or after 30 minutes idle without sessions or jobs. `doctor --cleanup` skips startup locks and sweeps abandoned Chrome profiles.
- `audit-status` reports a lost worker as an error. `audit-cancel` leaves finished jobs unchanged.

Use `bview COMMAND --help` for usage. Invalid flags, repeated single-value options, unknown JSON fields (on daemon requests, MCP tool arguments, or `--steps` objects), empty required `value` fields (`press`/`fill`/`type`/`eval`), and missing inputs are strictly rejected with exact valid field lists (zero silent false greens). Multiple isolated `--session ID`s execute concurrently in parallel against one shared daemon via per-session CDP connections and per-session locks.

bview opens web pages in a hidden headless Chrome and tells a coding agent what looks broken, written in pure [Blood](https://blood-lang.org) (`0.0.30`) with zero Node, zero Playwright, zero ImageMagick, and zero Python. It combines an instant `<5 ms` codebase UI+API route scanner (`bview discover` supporting Vue/Nuxt/React/Next/SvelteKit + FastAPI/Flask/custom Python `@*_route` with router/blueprint/Azure Functions `host.json` `/api` prefix resolution/Express/Hono while skipping test files and rejecting JS/TS template interpolations), settle-aware region-grouped ultra-compact element maps (`-98.79%` total JSON bytes vs raw DOM with uniquely stamped `data-bview-ref` attributes, `href`, visible text + aria descriptions, and honest `ready`/`status`), deterministic visual-QA + spacing + WCAG 2.1 accessibility checks (including live `.focus()` clipped focus-ring detection and `::before`/`::after` negative `z-index` pseudo-element contrast resolution), real Chrome monotonic request timings (`content_ready_ms`, `slow_requests[]`, cross-page `repeat_slow_apis[]`), page-by-page persisted resumable & cancellable async whole-site audits (`--async`, `audit-cancel`, `--resume`, `--from-repo`, `--base-url`, `--read-only`, `--require-auth`, `--steps`, `--runs N`), side-by-side multi-role permission diffs (`bview role-diff`), human-readable strictly `<880 KB` sandbox-ready interactive-lightbox HTML reports (`report.html` auto-capturing screenshots whenever enabled, deduplicated razor-sharp `1280 px` `q=82` embedded WebP thumbnails with guaranteed equal per-page slots + opportunistic full-HD sibling PNG upgrade + sandbox preview notice for non-embedded viewports/Clean toggle, working `flex-shrink: 0` Fit + `100%`–`300%` zoom/pan lightbox controls, `page_index`-keyed redirect card matching, plain-English issue titles, collapsed technical details, 1-click `"Copy fix for agent"`, wrapped viewport tags, empty-filter card hiding, and Light/Dark toggle), pure-Blood 5×7 pixel-font callout PNGs with a dedicated `28 px` top banner strip for page-level flags (zero logo overlap!), HTTP/1.1 + HTTPS TLS 1.3 Keep-Alive virtual-user load testing with gradual ramp-up & extended latency histograms, zero-knowledge 1Password blind login (`bview_login` accepting `url` directly with `60 s` Touch ID IPC timeout + `login-status` + automatic screenshot password masking), and a live background visual QA watcher.

## What it checks

| Bug | Severity | Left alone on purpose |
|---|---|---|
| `STUCK_LOADING`: page blocked by spinner/skeleton/`Loading…` when `settle_ms` expires (`ready: false, status: "SETTLE_CAPPED"`) | `critical` | async SPAs that finish within `settle_ms` (default `5000 ms`, max `15000 ms`, `>= 250 ms` network quiet) and offscreen `loading="lazy"` images |
| `STILL_FETCHING`: slow in-flight request/image still fetching when `settle_ms` expires (no visible spinner/skeleton; merged with co-occurring `EMPTY_IMAGE`) | `medium` | offscreen lazy images (`rect.top >= vh - 1` below-fold edge case exempted!) |
| `AUTH_LOST`: authenticated audit redirected to `/login`/`/signin`/`/auth` or landed on a password login form (`status: "auth_lost"`, aborts on first non-exempt route failure or 2 consecutive non-exempt redirects) | `critical` | token-gated & onboarding routes (`/invite`, `/accept-invite`, `/reset-password`, `/forgot-password`, `/verify`, `/activate`, `/logout`, `/login`, `/signin`) recorded cleanly as `status: "redirected"` without aborting |
| `BROKEN_IMAGE` / `EMPTY_IMAGE`: `naturalWidth == 0`, missing/empty `src`, or unpainted `>= 24×24` thumbnail | `critical` | hidden elements (`display: none` / `visibility: hidden`) and below-fold/offscreen lazy images (`rect.top >= vh - 1`) |
| `JS_EXCEPTION` / `HTTP_ERROR (5xx)` / `NETWORK_FAILED` (`status: "network_error"` on Chrome interstitials / offline `ERR_*`) | `critical` | stale pre-login errors (auto-cleared after login & on fresh navigation); static `.js`/`.css`/`.woff2`/`.png` & `304`/cache hits hidden in `network` by default |
| `CLIPPED`: hard-clipped visible text on buttons, badges, pills, or headings | `high` (`low` for opt-in `--flag-ellipsis`) | CSS `line-clamp` (`-webkit-line-clamp`), `text-overflow: ellipsis` (opt-in via `--flag-ellipsis`), checkboxes/switches/radios, empty `::before`/`::after` click-area expanders, non-text thumbnail wrappers (`<= 8 px`), `sr-only`, items scrolled out of ancestor clip rect |
| `HORIZONTAL_OVERFLOW` / `OCCLUDED` / `ZERO_SIZE_INTERACTIVE` | `high` | `overflow-x: auto\|scroll` carousels, open modal dialogs, floating dropdowns/popovers (`role="listbox"|"menu"|"dialog"`, Radix/Floating UI portals), custom `<= 24×24` checkboxes |
| `OVERLAP` / `ROW_MISALIGNMENT` / `TOUCHING_CONTROLS` (including standalone buttons touching adjacent cards `0–2 px` at all desktop widths) / `UNEVEN_SPACING` / `DUPLICATE_TRUNCATED_LABEL` / `DUPLICATE_ITEM_LABEL` (`>= 3` sibling placeholder/untagged badges across the full document height including below-fold cards, or repeated short captions on media/thumbnail cards without distinct primary heading titles) / `EMPTY_PLACEHOLDER` (including `<button>` thumbnails via `--detect-placeholders`) | `medium` | open floating dropdowns/popovers over page content, shared category badges on sibling cards with distinct `h1`–`h6`/strong titles, symmetric CSS grids & wrapped last rows, consecutive vertical list/table/feed rows (including parent `<li>`/`<div>`/`<tr>` 1px borders), bordered table/switch rows, segmented button groups (`role="group"|"tablist"`, `.btn-group`), input adornments (`Show`/`x`), custom checkboxes, positioned overlay action buttons over thumbnail cards, `space-between` headers |
| `LOW_CONTRAST` (WCAG 2.1 `< 4.5:1` normal / `< 3.0:1` large) / `CLIPPED_FOCUS_OUTLINE` (live `.focus({ preventScroll: true })` outline & `box-shadow` check with strict `< 2.0 px` clearance) / `MISSING_A11Y_NAME` / `SMALL_TARGET` (rounded `< 24×24 px`) (`--a11y`, enabled in `audit`) | `high` / `medium` | disabled controls, elements over CSS `background-image`/gradients, transparent elements backed by negative `z-index` `::before`/`::after` colored pseudo-elements (e.g. ink-stamp `<mark>`), inline text links (`display: inline`), custom checkboxes/radios, negative `outline-offset` inset rings |
| `SLOW_PAGE` / `SLOW_REQUEST` (real Chrome monotonic durations, once per page, ALL requests `> warn_ms`, plus cross-page `repeat_slow_apis[]`) | `medium` | cached `304`/`fromDiskCache` responses |

Every `check` and `audit` report includes an unambiguous `status` enum (`"pass" | "redirected" | "visual_bugs" | "slow_only" | "SETTLE_CAPPED" | "not_ready" | "auth_lost" | "invalid_url" | "network_error" | "session_lost" | "busy" | "tool_error"`), `page_load_ms` + `content_ready_ms`, per-page `unique_bug_count` (never merging bugs from two different pages into one group!), compact `grouped_bugs[]` with human-readable `label` + `0600` `raw_bugs_path` sidecar by default, and page-by-page persisted run folders under `/tmp/bview-runs/<run-id>/` with an auto-generated human-readable (strictly `<880 KB`) sandbox-ready crisp-WebP zoomable-lightbox `report.html`.

## Ground rules

Every version keeps to these invariants:

- Chrome stays strictly headless (`--headless=new`). No window opens, no Dock icon bounces, and nothing steals focus.
- It uses an isolated temporary profile (`0700`), never your personal browser profile, and Chrome binds strictly to `127.0.0.1:<ephemeral>`.
- The daemon listens on a `0600` Unix socket in a `0700` directory: `<state dir>/ipc/daemon.sock`, or `/tmp/bview-<uid>/` when that path is too long. Both ends check the other's user through the kernel, the client also checks the daemon's PID, and every request carries a token. `BVIEW_IPC=tcp` selects loopback TCP. bview also falls back to it when no socket can be bound. `bview status --json` shows which one is in use as `ipc`.
- bview creates the state directory with mode `0700` and sets `state.json` to `0600` on every save. If startup fails after the daemon records its Chrome process, bview stops that browser.
- **Parallel sessions & per-session busy protection:** Each `--session ID` gets its own isolated CDP `BrowserContext` AND its own dedicated WebSocket connection inside the concurrent daemon worker pool, so parallel agents or desktop + mobile sessions run concurrently without blocking, clobbering, or colliding (including serialized cold-start locking so parallel launches attach to ONE daemon). Concurrent requests targeting the **same** busy `--session ID` receive structured `status: "busy"` (with `elapsed_ms`, `active_op`, `progress`, `run_dir`, `still_running: true`) — bview NEVER kills an active daemon or spawns a duplicate! `bview doctor --cleanup` cleanly stops orphaned/stale daemons AND idle `0`-session daemons (leaving `daemon=false, chrome_procs=0`), while keeping busy daemons with active sessions or running audits alive (`skipped_busy: true`).
- Every logical `--session` gets its own isolated CDP `Target.createBrowserContext`. Calling any session-operating command other than `open` (or `login` with `url`) with a missing or closed `--session` returns `ok: false, status: "session_lost", error_code: "session_lost"`.
- `Authorization`, `Bearer`, `Cookie`, `Set-Cookie`, `X-API-Key`, and `input[type=password]` values are redacted across all CLI, MCP, console, and network outputs — and every visible password input box is masked with a solid dark redaction rectangle on all screenshots.
- `bview login` accepts `--url` / `url` directly (auto-opening a session if needed), uses a `60,000 ms` daemon IPC timeout for 1Password Touch ID approval, enforces strict `0600` allowlist permissions, verifies live `window.location.origin`, skips `"Show password"`, requires mandatory login proof, zeroizes credential buffers, and sets `blind_locked = true`.
- `bview load` defaults to loopback-only (`localhost`, `127.0.0.1`, `[::1]`), uses HTTP/1.1 + HTTPS TLS 1.3 (AWS-LC, certificates always verified) Keep-Alive connection reuse with separate `avg_connect_ms`, gradual ramp-up (`--ramp-ms`), exact `status_codes` breakdown, `ok_p50`/`ok_p95`/`ok_p99` + `p95_capped`/`p99_capped`, `small_sample_warning` / `near_timeout_warning`, multi-URL scenarios, latency histograms, and automatic circuit breaker (`--max-error-pct`).
- `--read-only` / `read_only: true` refuses clicking mutating/destructive action controls (`Delete`, `Remove`, `Publish`, `Approve`, `Save`, `Submit`, `Pay`, `Charge`, `Generate`, `Re-run`/`Rerun`, `Sync`, `Invite`, `Request changes`, `Start run`, `Cancel`, `Send`, `Trigger`, `Reset`, `Archive`, `Revoke`, `Promote`, `Deploy`, `Create`, `Run now`, `Retry`) and bulk mutating controls (`Approve all`, `Delete all`, `Publish all`, etc.) even when marked `role="tab"`, while allowing pure navigation tabs (`Review & Publish`) and non-mutating `<a href>` nav links.
- `BVIEW_OFF=1` acts as an instant kill switch (`exit 78` in CLI, `{"bypassed":true}` in MCP, `0` Chrome spawns).

## Commands

```sh
# Pool lifecycle & orphan/selective owner cleanup
bview up | down | status | doctor [--cleanup] [--session-owner ID] [--json]

# Instant (<5ms) codebase UI+API route discovery (Vue/Nuxt/React/Next/SvelteKit + FastAPI/Express/Hono/Azure)
bview discover [DIR] [--base-url URL] [--session ID] [--include-mutating] [--crawl] [--param k=v] [--json]

# READY = [--wait-text T] [--wait-selector CSS] [--wait-api R] [--ignore-polling]
# Navigation, region-grouped map with visible text, single-page check, candidate-vs-control compare & whole-site audit
bview open <url> [--session ID] [--session-owner ID] [--cookie-jar PATH | --share-session NAME] [--persist-jar] [--viewport desktop|iphone15|WxH] [--read-only] [READY] [--settle-ms N] [--json]
bview nav <url> [--session ID] [--session-owner ID] [--cookie-jar PATH | --share-session NAME] [--persist-jar] [--read-only] [READY] [--settle-ms N] [--json]
bview map [<url>] [--session ID] [--session-owner ID] [--cookie-jar PATH | --share-session NAME] [--persist-jar] [--viewport ...] [--full] [READY] [--settle-ms N] [--json]
bview check (<url> | --session ID) [--session-owner ID] [--cookie-jar PATH | --share-session NAME] [--persist-jar] [--viewports ...] [--control-url URL | --control-file JSON] [--assert-role R[:NAME]] [--assert-selector CSS] [--scope CSS] [--steps JSON] [--runs N] [--a11y] [READY] [--settle-ms N] [--warn-ms N] [--annotate out.png] [--full-page] [--full-bugs] [--detect-placeholders] [--flag-ellipsis] [--clear-errors] [--save-baseline DIR | --baseline DIR [--diff-only] [--diff-threshold PCT]] [--json]
bview compare (<control-url|control.json> <candidate-url> | <candidate-url> --control-url URL | --control-file JSON) [--viewports ...] [--a11y] [--assert-role R[:NAME]] [--assert-selector CSS] [--scope CSS] [--session-owner ID] [READY] [--settle-ms N] [--json]
bview audit (<urls-csv> | --from-repo DIR --base-url URL | --resume DIR) [--base-url URL] [--viewports ...] [--session ID] [--read-only] [--require-auth] [--steps JSON] [--runs N] [--async] [READY] [--settle-ms N] [--warn-ms N] [--annotate PATH|auto] [--html-report PATH] [--portable-html] [--full-page] [--full-bugs] [--detect-placeholders] [--flag-ellipsis] [--baseline REPORT.json|DIR] [--save-baseline DIR] [--diff-only] [--diff-threshold PCT] [--ignore PATH] [--json]
bview audit-status <job_id|run_dir> [--json]
bview audit-cancel <job_id|run_dir> [--json]

# Multi-role permission & UI visibility diff, ignore rule writer & run cleanup
bview role-diff --urls CSV --sessions admin:s1,reviewer:s2,readonly:s3 [--settle-ms N] [--json]
bview ignore --add <pattern> [--kind K] [--page P] [--out PATH] [--json]
bview clean [--older-than-hours N] [--json]

# Race conditions & redacted Markdown evidence card
bview scenario <file.json> [--order b,a] [--session ID] [--viewport ...] [--settle-ms N] [--timeout-ms N] [--json]
bview report (<url> | --session ID) [--out card.md] [--full-page] [--route R] [--status S] [--method M] [--since-ms N] [--until-ms N] [--all-network] [READY] [--json]

# Pure-Blood PNG pixel-diff & crimson callout annotation
bview diff <a.png|url-a> <b.png|url-b> [--out diff.png] [--viewport desktop|iphone15] [--threshold N] [--settle-ms N] [--json]

# Safe Keep-Alive HTTP/HTTPS + multi-URL + signed-in RAM-cookie virtual-user load testing & approved endpoint timings
bview load (<url> | --urls CSV) [--session ID] [--users N] [--duration-ms N] [--ramp-ms N] [--mode http|browser] [--max-error-pct N] [--ignore-status CSV] [--confirm-remote] [--timeout-ms N] [--json]
bview timing <url> [--runs N] [--warmup K] [--mode http|browser] [--allow-host HOST]... [--cookie-jar PATH | --share-session NAME] [--persist-jar] [--handle] [--json]
bview bench-endpoint <url> [--runs N] [--warmup K] [--allow-host HOST]... [--cookie-jar PATH] [--handle] [--json]

# Offline (<30ms, 0 Chrome spawns) export sanitization & MCP/API response comparison
bview export-sanitize <input_json_or_har> [-o <output>] [--json]
bview mcp-compare <baseline.json> <candidate.json> [--ignore-field <path>]... [--json]

# Zero-knowledge 1Password blind login (pass --url directly or reuse --session) + login-status + <5 ms RAM-only auth cloning
bview login --grant <alias> [--session <id>] [--url <url>] [--config PATH] [--expect-selector CSS] [--json]
bview login-status --session <id> [--json]
bview auth-clone --from <src_session> --to <dst1,dst2,...> [--json]

# Live background visual QA watcher & interactive actions
bview watch <url> --dir <path> [--viewports desktop,iphone15] [--status-file PATH] [--debounce-ms N] [--once] [--json]
bview click <selector|@eN> | --ref <N> [--session ID] [--read-only] [--timeout-ms N] [--json]
bview fill (<selector|@eN> | --ref <N>) <value> [--session ID] [--timeout-ms N] [--json]
bview upload (<selector|@eN> | --ref <N>) <file>... [--session ID] [--timeout-ms N] [--json]
bview type <text> [--session ID] [--json]
bview press <key> [--session ID] [--json]
bview wait [<selector-or-ms>] [--text STR] [--gone-text STR] [--gone-selector CSS] [--url-contains STR] [--session ID] [--timeout-ms N] [--json]
bview eval <js> [--session ID] [--json]
bview console [--session ID] [--json]
bview network [--session ID] [--route R] [--status S] [--method M] [--since-ms N] [--until-ms N] [--all-network] [--json]
bview screenshot <out.png> [--session ID] [--viewport ...] [--full-page] [READY] [--settle-ms N] [--json]
bview sessions [--session-owner ID] [--json]
bview close [<session_id>] [--session-owner ID] [--json]

# Dedicated stdio JSON-RPC 2.0 MCP server (23 tools, compact tools/list under 6,144 bytes for a one-digit request ID) & adversarial self-test suite
bview mcp
bview torture-check [--all | --only 1,5,41] [--json]
```

## Pages that never go quiet

By default a page is ready when it has loaded, shows no loading indicator, and has no network traffic for 250 ms. A dashboard that polls never gets there, so it reports `ready:false` or `SETTLE_CAPPED` after the full settle time. `settle_reason` then says why. Tell bview what ready means:

```sh
bview open http://127.0.0.1:5173/jobs --session s --ignore-polling
bview check http://127.0.0.1:5173/jobs --wait-text "3 jobs running" --json
bview map --session s --wait-selector "#results" --wait-api "/api/jobs"
```

| Flag | Ready when |
|---|---|
| `--wait-text T` | the text is visible |
| `--wait-selector CSS` | the element is visible |
| `--wait-api R` | a response from this route has arrived, with any status |
| `--ignore-polling` | the network is quiet, apart from GET requests that the page repeats. Stays on for the session |

- `--wait-*` flags combine, and all of them must hold. They replace the network rule, not the page rules: fonts, images and loading indicators must still finish. So a spinner still fails the check.
- An unmet rule gives `ready:false` with `"settle_reason":"waiting_for(text=...)"`, and `check` exits 1. The text and JSON reports show the first nonempty `settle_reason` across viewports.
- A repeat counts as polling only for an XHR/fetch GET that already finished on this page. A navigation or a write (such as a POST) resets this, because the page then reads real new data. A long poll that never answers is not a repeat, so use a `--wait-*` flag for it.
- With `check` or `audit`, `--wait-*` applies before `--steps` on each page. After a step runs, viewport checks allow the original text or element to disappear. Use a `wait` step for the new page state.
- MCP takes the same rules as one object: `"ready":{"text":"...","selector":"...","api":"...","ignore_polling":true}`.

## Race conditions

Two requests can finish in the opposite order from the one you tested. `bview scenario` makes that happen on purpose. It holds the responses you name, runs the steps, and then releases the responses in each order on a fresh tab.

```json
{
  "name": "tenant switch",
  "url": "http://127.0.0.1:5173/",
  "hold": [{"id": "a", "route": "/api/tenant/a"}, {"id": "b", "route": "/api/tenant/b"}],
  "steps": [{"action": "click", "selector": "#a"}, {"action": "click", "selector": "#b"}],
  "watch": "#tenant-name",
  "assert": [{"text": "Tenant b"}, {"api": "/api/tenant/", "status": "200", "count": 2}]
}
```

```text
$ bview scenario race.json
bview scenario [diverged] tenant switch http://127.0.0.1:5173/ (2 order(s), 3707 ms)
  [pass] a -> b
    ...
  [assert_failed] b -> a
    release:b: http://127.0.0.1:5173/ "Tenant" | Tenant b
    release:a: http://127.0.0.1:5173/ "Tenant" | Tenant a
    FAIL text Tenant b
  The page ends in a different state per order (compared: url, heading, #tenant-name).
  rerun one order: --order b,a
```

- **Result:** `pass`, `diverged` (the end state depends on the order), `assert_failed`, `race_not_exercised` (a hold never matched, so nothing was proven) or `error`. Only `pass` exits 0.
- **Each run reports** the responses that were outstanding together, `completion_order`, `canceled` requests that the page aborted itself, a sample of URL, heading and `watch` after each release, `navigations` and `redirects`.
- **Orders:** by default the listed order and its reverse. Set `orders` for others (at most 6), or `--order b,a` to repeat one.
- **Holds** match XHR and fetch requests, at most 5. Without `steps`, the page load itself is held. Without `hold`, the file is a plain multi-step test.
- **Asserts:** `text`, `gone_text`, `selector`, `gone_selector`, `url_contains`, `api` with optional `status` and `count`, and `no_console_errors`. A request that the page aborts does not count as a call. `ready` takes the rules of the previous section.
- `--session ID` uses the cookies of that session in new tabs. The session's own tab stays where it is.

## Evidence cards

```sh
bview report http://127.0.0.1:5173/orders --out evidence.md --route /api/
bview report --session s --status 5xx
```

The card holds the URL, title, heading, HTTP status, readiness, console errors, matching HTTP calls (failures first) and a link to a PNG that is written next to it with the same name. Without `--out` it goes to a private run folder that `bview clean` removes. The command prints the Markdown, or JSON with `--json`.

Secrets, email addresses and URL query values are removed from the text, and page text sits in code spans, so it cannot break the table or mention anyone. The screenshot hides password fields only. Look at it before you share it.

## Network filters

`bview network --route "/api/*" --status 4xx,5xx --since-ms 5000` shows only what matters. A route that ends in `*` matches the start of the path. Other text matches any part of the URL. `--status` takes codes, classes, `failed` and `pending`. `--since-ms N` keeps requests that started in the last N ms, and `--until-ms N` keeps those that started at least N ms ago. A named route, status or method also shows matching assets and cache hits, which the default view hides. Each entry has `age_ms`. The last 200 requests are kept.

## Select local files

Open a trusted page first. The page can read the selected files immediately and may submit them automatically. Chrome fires `input` and `change` on the file input. Success confirms selection only. Check the page for the result of any import.

If a daemon from an earlier version is still running, end its sessions with `bview down` when safe and open a fresh session before using `upload`.

```sh
bview upload '#csv' sample.csv --session import --json
bview map --session import
bview upload --ref 3 first.csv second.csv --session import --json
bview check --session import --steps '[{"action":"upload","selector":"#csv","file":"sample.csv"}]'
```

Use a CSS selector, `@e3`, or `--ref 3` from the same session's map. Multiple files require an input with `multiple`. Paths resolve from the caller's working directory. A missing, unreadable, non-regular or fenced file fails the whole command with exit 2. The `bsafe` secret-file fence checks both the given path and the resolved path. Success returns redacted basenames, for example `{"uploaded":true,"files":["sample.csv"],"count":1}`.

MCP `bview_upload` takes exactly one of `selector` or `ref` (positive integer or `"@e3"`) and one of `file` (string) or `files` (nonempty string array). Optional fields are `session_id` and `timeout_ms`. In `check` and `audit` steps use `"action":"upload"` with the same target and file fields, an optional `timeout_ms` and an optional `url` filter. Daemon requests use `files` and either `selector` or `by_ref:true` with `ref_id`.

## Failed actions tell the agent how to recover

A failed `click`, `fill`, `upload` or `check` returns why it failed, where the page is now, and up to 3 live refs that best match the lost target. The CLI (`--json`) and MCP return the same JSON:

```json
{"ok":false,"status":"tool_error","error_code":"STALE_REF","code":"STALE_REF","error":"ref is stale for click: ...","current_url":"http://127.0.0.1:5173/settings","auth_redirected":false,"suggested_refs":[{"ref":"@e12","role":"button","name":"Save changes","text":"Save changes","score":80}]}
```

| `error_code` | Meaning |
|---|---|
| `STALE_REF` / `REF_NOT_FOUND` | The mapped element is gone / that ref was never mapped |
| `ELEMENT_NOT_FOUND` | The CSS selector matches nothing usable |
| `NOT_FILE_INPUT` / `MULTIPLE_NOT_ALLOWED` | Choose a file input that permits the requested number of files |
| `DETACHED_ELEMENT` / `OBSCURED_ELEMENT` | The element left the page during the action / a dialog or overlay covers it (click only) |
| `ACTION_TIMEOUT` | The page did not answer in time (5 s at most; `--timeout-ms` can lower it for click, fill and upload) |
| `AUTH_REDIRECT` | The page moved to a sign-in URL (`/login`, `/signin`, `/auth`, `/oauth`, `/sso`) or answered HTTP 401/403 |

- **Use a suggestion directly:** `bview click @e12`, or `"ref": "@e12"` over MCP. Refs you already hold keep their target, because recovery numbers new elements after the highest known ref.
- **`score`** (0–100) rates role, label words and distance. A low score is only a nearby control, so read the name first. Unrelated irreversible controls (`Delete`, `Pay`, `Publish`...) are never suggested.
- **A ref never falls through to a different element.** If the page re-rendered, the old position only counts when tag and label still match.
- **Expected sign-ins are not errors:** clicking "Sign in", checking `/login` itself, or opening `/` while signed out.
- A `check` without `--session` has no live refs, so its `suggested_refs` is empty.

## Visual baselines without image tokens

```sh
bview audit /,/settings --base-url http://127.0.0.1:5173 --viewports desktop,iphone15 --save-baseline .bview/baseline
bview audit /,/settings --base-url http://127.0.0.1:5173 --viewports desktop,iphone15 --baseline .bview/baseline --diff-only --json
```

- **Clean match:** a report under 2 KB with `"baseline_status":"clean"`, `"images_emitted":0` and `"diff_pct":0.0`. No image is embedded or written to disk.
- **Regression:** `"baseline_status":"regressed"`, the exact `diff_bbox` in CSS px, `diff_pct`, and one WebP crop (at most 60 KB) at `diff_image_path`. Several regressions still give one image, of the worst one; `regressions[]` lists up to 5.
- **Exit code:** `0` only when every compared page is clean and ready. A page without a saved baseline reports `baseline_missing` and fails.
- **Threshold:** by default a page regresses above 0.5% changed pixels, or when one region has 64 or more changed pixels (a recoloured button is far below 0.5% of a screenshot). `--diff-threshold PCT` replaces both rules with a plain percentage. Channel differences up to 10 of 255 count as equal.
- **Files:** one `0600` PNG per path + query, viewport and `--full-page` mode, with password fields masked. The host and port are not part of the name.
- Without `--diff-only`, the normal report gains a `visual_diff` object. `audit --baseline report.json` keeps its older meaning: list only new bugs.
- `--diff-only` cannot be combined with `--annotate`, `--html-report` or `--portable-html`.

## Measured numbers

The 1.6.0 release binary is `7.2 MB` on Apple Silicon and `8.7 MB` on Linux x86_64, with AWS-LC included. Its timings are in [BENCHMARKS.md](BENCHMARKS.md).

Measured earlier on Apple Silicon macOS with a Blood `0.0.25` release build (`4.7 MB`):

- **Razor-sharp WebP zoomable sandbox-ready `report.html` (hard `< 880 KB` cap, guaranteed per-page slot):** **`263,190 B` (`257.0 KB`)** for a **17-page × 2-viewport** audit (valid `data:image/webp;base64,` embedded for **ALL `17/17` pages** including page 17 `/products/97000050758`!), **`273,537 B` (`267.1 KB`)** for a **16-page × 4-viewport** audit (`64` full-HD sibling PNG pairs + `16` crisp `1280 px` `q=82` WebPs!), and **`74.6 KB`–`87.0 KB`** for 2-page × 2-viewport reports — with `flex-shrink: 0` working `150%`/`200%`/`300%` lightbox zoom (`1312 px → 3840 px` verified live in Chrome) + drag-to-pan, sandboxed preview notice (`"Full-HD PNGs & all viewports available when opened in browser"`), `page_index`-keyed redirect card matching (`/` → `/overview` table & card always agree), opportunistic full-HD sibling PNG upgrade (`data-full`), plain-English issue titles, collapsed `<details>` technical selectors, 1-click `"Copy fix for agent"`, wrapped viewport tags, empty-filter card hiding, and Light/Dark toggle
- **Bulletproof `ref` clicks & settle-aware `bview map`:** `bview_map` stamps every mapped DOM element with a unique `data-bview-ref="eN"` attribute, stores full unique `:nth-child` paths + bounding-box centers that only match again with the same tag and label (zero wrong-row clicks on identical-class rows!), and runs `wait_for_page_settle` honoring `settle_ms` before snapshotting (honestly reporting `ready: false, settle_capped: true` when capped)
- **Instant codebase UI+API route discovery (`bview discover`):** **`0–2 ms`** (`< 5 ms`) across Vue Router + React Router + Next.js + FastAPI/Flask (`APIRouter`/`Blueprint`/`include_router` `/api` prefix resolution) + custom Python `@ui_route`/`@api_route` + Azure Functions (`host.json` `extensions.http.routePrefix`, defaulting to `"/api"`), rejecting bogus HTTP method routes (`"/GET"`) and JS/TS template interpolations (`${...}` / `$:`) while skipping `*.test.*`/`*.spec.*`/`test_*.py`
- **Honest total JSON token/byte compression:** `69,273 B` SPA DOM → `835 B` region-grouped `bview map` JSON (`-98.79%`), `1,039 B` `bview check` JSON (`-98.50%`)
- **50-user HTTP/1.1 Keep-Alive load test:** **`24,986–36,182 req/s`**, `p50=0.96–1.40 ms`, `p95=1.16–2.45 ms`, `p99=1.31–3.35 ms`, **`13.1 MB` RSS**; Keep-Alive reused `4` TCP connections for `618` requests across 2 URLs; distinct `active_req_per_sec` vs `wall_req_per_sec` on slow tails + 9 extended latency histogram buckets (`<=50ms`..`>10s`)
- **Async auth audits, token-gated routes, cancellation & lifecycle cleanup:** `--async` preserves authenticated `session_id` via shared CDP browser context, exempts token-gated routes (`/invite`, `/reset-password`, `/verify`, `/logout`, etc.) as `status: "redirected"` without aborting, trips `status: "auth_lost"` on first non-exempt failure or 2 consecutive non-exempt login redirects, `bview audit-cancel` stops active jobs in `59 ms`, `bview_login` accepts `url` directly, and `bview doctor --cleanup` stops idle `0`-session daemons (`daemon=false, chrome_procs=0`) while skipping busy daemons (`skipped_busy: true`)
- **Signal precision & expanded read-only guard:** `0` false alarms on `23.98 px` rounded targets, `>= 2 px` focus clearance, negative `z-index` `::before`/`::after` ink-stamp `<mark>` backgrounds, shared category badges (`"Remote & Fleet"`) on sibling cards with distinct `<h3>` titles, stacked vertical `<li>`/`<div>`/`<tr>` list rows with parent 1px borders, open `role="listbox"` dropdowns, uniform CSS grids, and bordered switch rows; catches live `.focus()` cut-off focus rings, standalone buttons touching adjacent cards at `1280 px+`, and below-fold (`y >= 1900 px`) `3×` nested `<span class="badge">Untagged</span>` or `<button>` thumbnail cards (`DUPLICATE_ITEM_LABEL`)
- **Adversarial torture suite for 1.6.0** includes 46 checks on macOS `arm64` and Linux `x86_64`.

See [DESIGN.md](DESIGN.md), [BENCHMARKS.md](BENCHMARKS.md), and [STATUS.md](STATUS.md) for architecture and full measurements.

## Local usage log

Each finished call appends one JSON line to `~/.cache/bloodtools/telemetry.jsonl` through [btelemetry](https://github.com/vilmerfrost/btelemetry): the subcommand, the repository folder name, duration, peak memory, stdout bytes and exit code. It never records arguments, URLs, paths or output, and nothing leaves the machine. The background pool and async audit workers add their own lines (`daemon`, `audit-job`) when they exit. Set `BLOODTOOLS_TELEMETRY=0` to turn it off, or `BLOODTOOLS_TELEMETRY_FILE=PATH` to move it.

## Build & Verify

```sh
blood check
blood lint
blood test
blood build --release -o ./bview   # requires Blood 0.0.30 and a C compiler
./bview doctor --json
./bview torture-check --all
```

The HTTPS test needs `openssl` on `PATH`. The first build downloads the AWS-LC archive that `tls.awslc` pins by SHA-256. Later builds work offline.

## License

[MIT](LICENSE)
