<picture>
  <source media="(prefers-color-scheme: dark)" srcset="logo/wordmark-dark.svg">
  <img src="logo/wordmark-light.svg" alt="bview" height="56">
</picture>

bview opens web pages in a hidden headless Chrome and tells a coding agent what looks broken, written in pure [Blood](https://blood-lang.org) (`0.0.25`) with zero Node, zero Playwright, zero ImageMagick, and zero Python. The agent gets an ultra-compact element map (`-98.94%` total JSON bytes vs raw DOM), grouped visual-QA bug reports with calibrated severities, pure-Blood 5×7 pixel-font callout PNG annotations (`+3 px` outward padding + clean `*-clean.png` pairs), whole-site multi-page × multi-viewport audits with baseline diffing, safe HTTP/HTTPS & signed-in virtual-user stress testing, zero-knowledge 1Password blind login with mandatory login proof and automatic screenshot password masking, read-only QA guards, and a live background visual QA watcher.

## What it checks

| Bug | Severity | Left alone on purpose |
|---|---|---|
| `STUCK_LOADING`: page still spinning/skeleton/`Loading…` when `settle_ms` expires (`ready: false, status: "not_ready"`) | `critical` | async SPAs that finish within `settle_ms` (`3000–15000 ms`, `>= 250 ms` network quiet) |
| `BROKEN_IMAGE` / `EMPTY_IMAGE`: `naturalWidth == 0`, missing/empty `src`, or unpainted `>= 24×24` thumbnail | `critical` | elements hidden with `display: none` / `visibility: hidden` |
| `JS_EXCEPTION` / `HTTP_ERROR (5xx)` | `critical` | stale pre-login errors (auto-cleared after login & on fresh navigation) |
| `CLIPPED`: hard-clipped text on buttons, badges, pills, or headings | `high` (`low` for ellipsis) | `text-overflow: ellipsis` in table/list cells, `1×1`/`<=2px` `sr-only` / `visually-hidden` text, items scrolled out of ancestor clip rect |
| `HORIZONTAL_OVERFLOW` / `OCCLUDED` / `ZERO_SIZE_INTERACTIVE` | `high` | `overflow-x: auto\|scroll` carousels, open modal dialogs & full-viewport fixed overlays, custom `<= 24×24` checkboxes |
| `OVERLAP` / `ROW_MISALIGNMENT` / `SLOW_PAGE` / `SLOW_REQUEST` | `medium` | input adornments (`Show`/`x`), custom checkboxes, positioned overlay action buttons (`Compare`/`Drag`) over thumbnail images |
| `CONSOLE_ERROR` / `HTTP_ERROR (4xx)` / `NETWORK_FAILED` | `high` | expected ignored status codes in `bview load` (default `401`, still reported in `status_401`) |

A single fast CDP evaluation collects raw layout facts, and all bug classification, deduplicated grouping (`grouped_bugs[]`), 2D AABB intersection math, PNG decoding/encoding, pixel-diff clustering, password redaction boxes, and crimson 5×7 pixel-font callout rendering run deterministically in pure Blood.

## Ground rules

Every version keeps to these invariants:

- Chrome stays strictly headless (`--headless=new`). No window opens, no Dock icon bounces, and nothing steals focus.
- It uses an isolated temporary profile (`0700`), never your personal browser profile.
- Chrome's debug port binds strictly to `127.0.0.1` on an ephemeral port.
- Every logical `--session` gets its own isolated CDP `Target.createBrowserContext` (separate cookies, `localStorage`, viewport, console, and network ring buffers).
- `Authorization`, `Bearer`, `Cookie`, `Set-Cookie`, `X-API-Key`, and `input[type=password]` values are redacted across all CLI, MCP, console, and network outputs — and every visible password input box is automatically masked with a solid dark redaction rectangle on all screenshots (`screenshot`, `check --annotate`, `diff`, `audit`).
- `bview login` enforces strict `0600` grant allowlist permissions, verifies live CDP `window.location.origin`, selects real submit controls (never blindly clicking `"Show password"`), requires mandatory login proof (`ok: false, logged_in: false, reason: "login_not_verified"` + immediate password wipe on failure), zeroizes credential buffers, clears stale pre-login errors on success, and sets `blind_locked = true`.
- `bview load` defaults to loopback-only (`localhost`, `127.0.0.1`, `[::1]`), refuses non-loopback targets without `--confirm-remote` (or `~/.config/bview/load-allowlist.toml`), supports signed-in `GET`-only `--session <id>` RAM cookies with zero leaks, reports explicit `status_401` counts, and trips an automatic circuit breaker when `5xx`/timeout rate exceeds `--max-error-pct` (default `15%`).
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
bview check [<url>] [--session ID] [--viewports 1280x800,1440x900,1728x1117,1920x1080] [--settle-ms N] [--warn-ms N] [--annotate out.png] [--full-page] [--clear-errors] [--json]
bview audit <urls-csv> [--viewports desktop,iphone15] [--session ID] [--settle-ms N] [--warn-ms N] [--annotate PATH] [--full-page] [--baseline PATH] [--ignore PATH] [--json]

# Pure-Blood PNG pixel-diff & crimson callout annotation
bview diff <a.png|url-a> <b.png|url-b> [--out diff.png] [--viewport desktop|iphone15] [--threshold N] [--settle-ms N] [--json]

# Safe virtual-user stress testing (HTTP/HTTPS TLS + signed-in RAM cookies + parallel browser contexts + circuit breaker)
bview load <url> [--session ID] [--users N] [--duration-ms N] [--mode http|browser] [--max-error-pct N] [--ignore-status CSV] [--confirm-remote] [--timeout-ms N] [--json]

# Zero-knowledge 1Password blind login + <5 ms RAM-only auth cloning
bview login --grant <alias> --session <id> [--config PATH] [--expect-selector CSS] [--json]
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
bview network [--session ID] [--json]
bview screenshot <out.png> [--session ID] [--viewport ...] [--full-page] [--settle-ms N] [--json]
bview sessions [--json]
bview close <session_id> [--json]

# Dedicated stdio JSON-RPC 2.0 MCP server (15 tools) & adversarial self-test suite
bview mcp
bview torture-check --all [--json]
```

## Measured numbers

Verified on Apple Silicon macOS with Blood `0.0.25` release build (`3.0 MB` native binary):

- **Honest total JSON token/byte compression:** `69,273 B` SPA DOM → `729 B` compact `bview map` JSON (`-98.94%`), `648 B` `bview check` JSON (`-99.06%`)
- **Planted bug precision:** `15/15` bugs caught, `0/5` false positives (`867 ms`)
- **Zero-FP filters & grouping:** `0` false alarms across `25` custom checkboxes + `sr-only` + thumbnail overlay controls + scrolled-out-of-view items; `10` clipped list items collapsed cleanly into `1` grouped finding (`count=10`) in `409 ms`
- **10-agent concurrency:** `10/10` isolated contexts simultaneously (`5 desktop` + `5 iphone15`), `0` leaks, `0` zombie targets (`1,168 ms`)
- **50-user HTTP load test:** `28,774.0 req/s`, `p50=1.67 ms`, `p95=2.25 ms`, `p99=2.91 ms`, `11.53 MB` RSS; signed-in `--session` load `6,040` `200 OK` requests with `0` `401`s and `0` cookie leaks
- **Pure-Blood PNG diff & 5×7 callout annotations (`1440×900`):** `3 ms` diff + exact changed bounding box (`40,40 152×40`) + outward-padded crimson boxes, 5×7 pixel-font callout pills (`#1 CLIP`, `#2 OVL`, `#3 IMG`, `#4 LOAD`), pointer arrows, and clean `*-clean.png` pairs
- **Zero-knowledge blind login + `auth-clone`:** `0600` enforced, origin-locked, `"Show password"` safely skipped, wrong-password rejected (`logged_in: false`, cleared, screenshot masked `12,240 px`), valid login auto-clears pre-login `401`s, `auth-clone` to `5` parallel workers in **`1 ms`**
- **Whole-site audit:** `3` pages × `2` viewports in 1 call (`6` annotated + `6` clean PNGs, baseline repeat = `0` `new_bugs`)
- **Adversarial torture suite:** **`17/17 PASS`** (`37,361 ms`), `0` leftover Chrome processes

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
