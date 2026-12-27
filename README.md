<picture>
  <source media="(prefers-color-scheme: dark)" srcset="logo/wordmark-dark.svg">
  <img src="logo/wordmark-light.svg" alt="bview" height="56">
</picture>

bview opens web pages in a hidden headless Chrome and tells a coding agent what looks broken, written in pure [Blood](https://blood-lang.org) (`0.0.25`) with zero Node, zero Playwright, zero ImageMagick, and zero Python. The agent gets an ultra-compact element map (`-98.94%` total JSON bytes vs raw DOM), compact grouped visual-QA reports (`< 10 KB` default stdout with `0600` `raw_bugs_path` sidecars and `unique_bug_count`), pure-Blood 5×7 pixel-font grouped non-overlapping callout PNG annotations (`CLIP x10`, `OVL x4`, `+3 px` outward padding + clean `*-clean.png` pairs), whole-site multi-page × multi-viewport audits with once-per-page timings and baseline diffing, safe HTTP/HTTPS & signed-in virtual-user stress testing with timeout-separated `ok_p50`/`ok_p95`/`ok_p99` percentiles, zero-knowledge 1Password blind login (`60 s` Touch ID IPC timeout + `login-status`) with mandatory login proof and automatic screenshot password masking, strict `session_lost` detection, offline/interstitial `network_error` detection, read-only QA guards, and a live background visual QA watcher.

## What it checks

| Bug | Severity | Left alone on purpose |
|---|---|---|
| `STUCK_LOADING`: page still spinning/skeleton/`Loading…` when `settle_ms` expires (`ready: false, status: "not_ready", settle_capped: true`) | `critical` | async SPAs that finish within `settle_ms` (`3000–15000 ms`, `>= 250 ms` network quiet) and offscreen `loading="lazy"` images |
| `BROKEN_IMAGE` / `EMPTY_IMAGE`: `naturalWidth == 0`, missing/empty `src`, or unpainted `>= 24×24` thumbnail | `critical` | hidden elements (`display: none` / `visibility: hidden`) and offscreen `loading="lazy"` / unintersected images (`> 50 px` outside viewport) |
| `JS_EXCEPTION` / `HTTP_ERROR (5xx)` / `NETWORK_FAILED` (`status: "network_error"` on Chrome interstitials / offline `ERR_*`) | `critical` | stale pre-login errors (auto-cleared after login & on fresh navigation); `304` / `fromDiskCache` / `fromPrefetchCache` hits hidden in `network` by default |
| `CLIPPED`: hard-clipped visible text on buttons, badges, pills, or headings | `high` (`low` for ellipsis) | `<input type="checkbox\|radio">`, `[role="checkbox\|switch\|radio"]`, empty `::before`/`::after` click-area expanders, elements with no visible text, non-text thumbnail wrappers with `<= 8 px` overflow, `text-overflow: ellipsis` in table/list cells, `sr-only`, items scrolled out of ancestor clip rect |
| `HORIZONTAL_OVERFLOW` / `OCCLUDED` / `ZERO_SIZE_INTERACTIVE` | `high` | `overflow-x: auto\|scroll` carousels, open modal dialogs & full-viewport fixed overlays, custom `<= 24×24` checkboxes |
| `OVERLAP` / `ROW_MISALIGNMENT` / `SLOW_PAGE` / `SLOW_REQUEST` / `EMPTY_PLACEHOLDER` (`--detect-placeholders`) | `medium` | input adornments (`Show`/`x`), custom checkboxes, positioned overlay action buttons (`Compare`/`Drag`) over thumbnail images; thumbnail slots with loaded `<img>`, `<svg>`, or CSS `background-image` |
| `CONSOLE_ERROR` / `HTTP_ERROR (4xx)` | `high` | expected ignored status codes in `bview load` (default `401`, still reported in `status_401`) |

Every `check` and `audit` report includes an unambiguous `status` enum (`"pass" | "visual_bugs" | "slow_only" | "not_ready" | "network_error" | "session_lost" | "tool_error"` with `ok: true` iff `status == "pass"`), `unique_bug_count` alongside `total_bug_instances`, once-per-page `page_load_ms` + `settle_ms_used` + `settle_capped`, and compact `grouped_bugs[]` + `0600` `raw_bugs_path` sidecar by default (pass `--full-bugs` / `include_raw_bugs: true` to inline raw `bugs[]`).

A single fast CDP evaluation collects raw layout facts, and all bug classification, deduplicated grouping (`grouped_bugs[]`), 2D AABB intersection math, PNG decoding/encoding, pixel-diff clustering, password redaction boxes, and grouped non-overlapping crimson 5×7 pixel-font callout rendering run deterministically in pure Blood.

## Ground rules

Every version keeps to these invariants:

- Chrome stays strictly headless (`--headless=new`). No window opens, no Dock icon bounces, and nothing steals focus.
- It uses an isolated temporary profile (`0700`), never your personal browser profile.
- Chrome's debug port binds strictly to `127.0.0.1` on an ephemeral port.
- Every logical `--session` gets its own isolated CDP `Target.createBrowserContext` (separate cookies, `localStorage`, viewport, console, and network ring buffers). Calling any session-operating command other than `open` with a missing or closed `--session` returns `ok: false, status: "session_lost", error_code: "session_lost"` (never silently spawning `about:blank`).
- `Authorization`, `Bearer`, `Cookie`, `Set-Cookie`, `X-API-Key`, and `input[type=password]` values are redacted across all CLI, MCP, console, and network outputs — and every visible password input box is automatically masked with a solid dark redaction rectangle on all screenshots (`screenshot`, `check --annotate`, `diff`, `audit`). Long URL query strings (`> 120 chars`) are cleanly truncated to `?<first 90 chars>...(+N chars)`.
- `bview login` uses a dedicated `60,000 ms` daemon IPC timeout for 1Password Touch ID approval, enforces strict `0600` grant allowlist permissions, verifies live CDP `window.location.origin`, selects real submit controls (never blindly clicking `"Show password"`), requires mandatory login proof (`ok: false, logged_in: false, reason: "login_not_verified"` + immediate password wipe on failure), zeroizes credential buffers, clears stale pre-login errors on success, and sets `blind_locked = true`. `bview login-status --session <id>` (and `bview_login_status` MCP) reports authentication state with `0` secrets exposed.
- `bview load` defaults to loopback-only (`localhost`, `127.0.0.1`, `[::1]`), refuses non-loopback targets without `--confirm-remote` (or `~/.config/bview/load-allowlist.toml`), supports signed-in `GET`-only `--session <id>` RAM cookies with zero leaks, separates non-timeout `ok_p50_ms`/`ok_p95_ms`/`ok_p99_ms` from overall percentiles with `p95_capped`/`p99_capped` flags, reports explicit `status_401` counts, and trips an automatic circuit breaker when `5xx`/timeout rate exceeds `--max-error-pct` (default `15%`).
- `--read-only` / `read_only: true` refuses clicking destructive/billing/approval buttons (`delete`, `remove`, `destroy`, `approve`, `publish`, `pay`, `purchase`, `charge`, `deploy`, `reset`).
- `BVIEW_OFF=1` acts as an instant kill switch (`exit 78` in CLI, `{"bypassed":true}` in MCP, zero Chrome spawns).

## Commands

```sh
# Pool lifecycle
bview up | down | status | doctor [--json]

# Navigation, ultra-compact map, multi-viewport visual QA & whole-site audit
bview open <url> [--session ID] [--viewport desktop|iphone15|WxH] [--read-only] [--settle-ms N] [--json]
bview nav <url> [--session ID] [--read-only] [--settle-ms N] [--json]
bview map [<url>] [--session ID] [--viewport ...] [--full] [--settle-ms N] [--json]
bview check [<url>] [--session ID] [--viewports 1280x800,1440x900,1728x1117,1920x1080] [--settle-ms N] [--warn-ms N] [--annotate out.png] [--full-page] [--full-bugs] [--detect-placeholders] [--clear-errors] [--json]
bview audit <urls-csv> [--viewports desktop,iphone15] [--session ID] [--settle-ms N] [--warn-ms N] [--annotate PATH] [--full-page] [--full-bugs] [--detect-placeholders] [--baseline PATH] [--ignore PATH] [--json]

# Pure-Blood PNG pixel-diff & crimson callout annotation
bview diff <a.png|url-a> <b.png|url-b> [--out diff.png] [--viewport desktop|iphone15] [--threshold N] [--settle-ms N] [--json]

# Safe virtual-user stress testing (HTTP/HTTPS TLS + signed-in RAM cookies + parallel browser contexts + circuit breaker)
bview load <url> [--session ID] [--users N] [--duration-ms N] [--mode http|browser] [--max-error-pct N] [--ignore-status CSV] [--confirm-remote] [--timeout-ms N] [--json]

# Zero-knowledge 1Password blind login (60s Touch ID timeout) + login-status + <5 ms RAM-only auth cloning
bview login --grant <alias> --session <id> [--config PATH] [--expect-selector CSS] [--json]
bview login-status --session <id> [--json]
bview auth-clone --from <src_session> --to <dst_session1,dst_session2,...> [--json]

# Live background visual QA watcher
bview watch <url> --dir <path> [--viewports desktop,iphone15] [--status-file PATH] [--debounce-ms N] [--once] [--json]

# Interactive ref-based and selector-based actions (+ smart waits & read-only guard)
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

# Dedicated stdio JSON-RPC 2.0 MCP server (16 tools) & adversarial self-test suite
bview mcp
bview torture-check --all [--json]
```

## Measured numbers

Verified on Apple Silicon macOS with Blood `0.0.25` release build (`3.2 MB` native binary):

- **Honest total JSON token/byte compression:** `69,273 B` SPA DOM → `729 B` compact `bview map` JSON (`-98.94%`), `832 B` `bview check` JSON (`-98.79%`)
- **Planted bug precision:** `15/15` bugs caught, `0/5` false positives (`829 ms`)
- **Zero-FP filters & optional placeholders:** `0` false alarms across `78` pseudo-`::after` custom checkboxes + `17` `6 px`-overflow non-text thumbnails + offscreen `loading="lazy"` broken images (`802 ms`), while `--detect-placeholders` catches blank thumbnail squares as `EMPTY_PLACEHOLDER` (`medium`)
- **Compact whole-site audit & grouped callouts:** `2` pages × `4` viewports returns `6,908 B` (`< 10 KB`) JSON with `grouped_bugs[]`, `0600` `raw_bugs_path` sidecar, `unique_bug_count: 6` (vs `60` total instances), `settle_capped: true`, once-per-page `page_load_ms`, `CLIP x10` non-overlapping callout PNG, truncated `> 120`-char queries, and hidden `304`/cache hits
- **10-agent concurrency:** `10/10` isolated contexts simultaneously (`5 desktop` + `5 iphone15`), `0` leaks, `0` zombie targets (`1,145 ms`)
- **50-user HTTP load test & timeout separation:** `31,974.0 req/s`, `p50=1.50 ms`, `p95=1.77 ms`, `p99=2.84 ms`, `12.21 MB` RSS; signed-in `--session` load `6,688` `200 OK` requests with `0` `401`s and `0` cookie leaks; mixed timeout-injecting load separates `ok_p95_ms=0.38 ms` from `p99_ms=121.21 ms` with `p99_capped: true`
- **Pure-Blood PNG diff & 5×7 callout annotations (`1440×900`):** `3 ms` diff + exact changed bounding box (`40,40 152×40`) + outward-padded crimson boxes, grouped non-overlapping 5×7 pixel-font callout pills (`CLIP x10`, `OVL x4`, `#1 IMG`, `#1 LOAD`), pointer arrows, and clean `*-clean.png` pairs
- **Zero-knowledge blind login + `login-status` + `auth-clone`:** `60 s` Touch ID IPC timeout, `0600` enforced, origin-locked, `"Show password"` safely skipped, wrong-password rejected (`logged_in: false`, cleared, screenshot masked `12,240 px`), valid login auto-clears pre-login `401`s, `login-status` CLI+MCP reports `logged_in: true` (`0` leaks), `auth-clone` to `5` parallel workers in **`4 ms`**
- **Adversarial torture suite:** **`20/20 PASS`** (`47,444 ms`), `0` leftover Chrome processes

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
