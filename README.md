<picture>
  <source media="(prefers-color-scheme: dark)" srcset="logo/wordmark-dark.svg">
  <img src="logo/wordmark-light.svg" alt="bview" height="56">
</picture>

bview opens web pages in a hidden headless Chrome and tells a coding agent what looks broken, written in pure [Blood](https://blood-lang.org) (`0.0.25`) with zero Node, zero Playwright, zero ImageMagick, and zero Python. The agent gets a compact element map (`-99.3%` bytes vs raw DOM), a crisp list of geometry/layout/console/network bugs, pure-Blood PNG diffs with crimson bug annotations, safe virtual-user stress testing, zero-knowledge 1Password blind login with `<5 ms` RAM auth cloning, and a live background visual QA watcher.

## What it checks

| Bug | Left alone on purpose |
|---|---|
| `CLIPPED`: text cut off by its own button, badge, pill, or heading | text shortened with `text-overflow: ellipsis` in table/list cells |
| `HORIZONTAL_OVERFLOW`: elements extending past the viewport | tables and carousels inside `overflow-x: auto\|scroll` |
| `OVERLAP` / `OCCLUDED`: overlapping controls or controls covered by a sticky bar | background page behind an open modal dialog / backdrop |
| `BROKEN_IMAGE` / `ZERO_SIZE_INTERACTIVE`: `naturalWidth == 0` images or `0×0` controls | elements hidden with `display: none` / `visibility: hidden` |
| `CONSOLE_ERROR`, `JS_EXCEPTION`, `HTTP_ERROR`, `NETWORK_FAILED` | |

A single fast CDP evaluation collects raw layout facts, and all bug classification, 2D AABB intersection math, PNG decoding/encoding, pixel-diff clustering, and crimson bounding-box rendering run deterministically in pure Blood.

## Ground rules

Every version keeps to these invariants:

- Chrome stays strictly headless (`--headless=new`). No window opens, no Dock icon bounces, and nothing steals focus.
- It uses an isolated temporary profile (`0700`), never your personal browser profile.
- Chrome's debug port binds strictly to `127.0.0.1` on an ephemeral port.
- Every logical `--session` gets its own isolated CDP `Target.createBrowserContext` (separate cookies, `localStorage`, viewport, console, and network ring buffers).
- `Authorization`, `Bearer`, `Cookie`, `Set-Cookie`, `X-API-Key`, and `input[type=password]` values are redacted across all CLI, MCP, console, and network outputs.
- `bview load` defaults to loopback-only (`localhost`, `127.0.0.1`, `[::1]`), refuses non-loopback targets without `--confirm-remote` (or `~/.config/bview/load-allowlist.toml`), and trips an automatic circuit breaker when `5xx`/timeout rate exceeds `--max-error-pct` (default `15%`).
- `bview login` enforces strict `0600` grant allowlist permissions, verifies the live CDP `window.location.origin` before invoking `op`, injects credentials via CDP `Input.insertText`, immediately zeroizes credential buffers, and sets `blind_locked = true` on the session so zero secret bytes ever reach the agent.
- `BVIEW_OFF=1` acts as an instant kill switch (`exit 78` in CLI, `{"bypassed":true}` in MCP, zero Chrome spawns).

## Commands

```sh
# Pool lifecycle
bview up | down | status | doctor [--json]

# Navigation, ultra-compact map, and multi-viewport visual QA (+ crimson bug PNG annotation)
bview open <url> [--session ID] [--viewport desktop|iphone15|WxH] [--json]
bview nav <url> [--session ID] [--json]
bview map [<url>] [--session ID] [--viewport ...] [--json]
bview check [<url>] [--viewports desktop,iphone15] [--annotate out.png] [--session ID] [--json]

# Pure-Blood PNG pixel-diff & crimson bounding-box annotation
bview diff <a.png|url-a> <b.png|url-b> [--out diff.png] [--viewport desktop|iphone15] [--threshold N] [--json]

# Safe virtual-user stress testing (HTTP swarm + parallel browser contexts + auto circuit breaker)
bview load <url> [--users N] [--duration-ms N] [--mode http|browser] [--max-error-pct N] [--confirm-remote] [--timeout-ms N] [--json]

# Zero-knowledge 1Password blind login + <5 ms RAM-only auth cloning
bview login --grant <alias> --session <id> [--config PATH] [--json]
bview auth-clone --from <src_session> --to <dst_session1,dst_session2,...> [--json]

# Live background visual QA watcher
bview watch <url> --dir <path> [--viewports desktop,iphone15] [--status-file PATH] [--debounce-ms N] [--once] [--json]

# Interactive ref-based and selector-based actions
bview click <selector> | --ref <N> [--session ID] [--json]
bview fill (<selector> | --ref <N>) <value> [--session ID] [--json]
bview type <text> [--session ID] [--json]
bview press <key> [--session ID] [--json]
bview wait <selector-or-ms> [--session ID] [--timeout-ms N] [--json]
bview eval <js> [--session ID] [--json]
bview console [--session ID] [--json]
bview network [--session ID] [--json]
bview screenshot <out.png> [--session ID] [--viewport ...] [--json]
bview sessions [--json]
bview close <session_id> [--json]

# Dedicated stdio JSON-RPC 2.0 MCP server (13 tools) & adversarial self-test suite
bview mcp
bview torture-check --all [--json]
```

## Measured numbers

Verified on Apple Silicon macOS with release build (`1.8 MB` native binary):

- **Daemon idle RSS:** `2.91 MB` (`2,976 KB`)
- **Token/byte compression:** `69,273 B` SPA DOM → `483 B` `bview map` (`-99.30%`), `366 B` `bview check` (`-99.47%`)
- **Planted bug precision:** `15/15` bugs caught, `0/5` false positives (`554 ms`)
- **10-agent concurrency:** `10/10` isolated contexts simultaneously (`5 desktop` + `5 iphone15`), `0` leaks, `0` zombie targets (`920 ms`)
- **50-user HTTP load test:** `31,126.0 req/s`, `p50=1.54 ms`, `p95=1.85 ms`, `p99=2.97 ms`, `10.45 MB` RSS (`10/10` parallel browser users `p95=241.38 ms`, circuit breaker verified on `500`s)
- **Pure-Blood PNG diff (`1440×900`):** `3 ms` diff + exact changed bounding box (`40,40 152×40`) + crimson `#F43F5E` box rendering
- **Zero-knowledge blind login + `auth-clone`:** `0600` enforced, origin-locked, `0` canary/cookie leaks, `auth-clone` to `5` parallel workers in **`2 ms`**
- **Live visual QA watcher:** `197 ms` automatic re-check on CSS edit (`ok: true → false → true`), `0` orphan Chrome processes
- **Adversarial torture suite:** **`10/10 PASS`**, `0` leftover Chrome processes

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
