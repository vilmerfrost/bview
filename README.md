<picture>
  <source media="(prefers-color-scheme: dark)" srcset="logo/wordmark-dark.svg">
  <img src="logo/wordmark-light.svg" alt="bview" height="56">
</picture>

bview opens web pages in a hidden headless Chrome and tells a coding agent what looks broken, written in pure [Blood](https://blood-lang.org) (`0.0.25`) with zero Node, zero Playwright, and zero Python. The agent gets a compact element map (`-99.3%` bytes vs raw DOM) and a crisp list of geometry, layout, console, and network bugs instead of a dump of the whole page.

## What it checks

| Bug | Left alone on purpose |
|---|---|
| `CLIPPED`: text cut off by its own button, badge, pill, or heading | text shortened with `text-overflow: ellipsis` in table/list cells |
| `HORIZONTAL_OVERFLOW`: elements extending past the viewport | tables and carousels inside `overflow-x: auto\|scroll` |
| `OVERLAP` / `OCCLUDED`: overlapping controls or controls covered by a sticky bar | background page behind an open modal dialog / backdrop |
| `BROKEN_IMAGE` / `ZERO_SIZE_INTERACTIVE`: `naturalWidth == 0` images or `0×0` controls | elements hidden with `display: none` / `visibility: hidden` |
| `CONSOLE_ERROR`, `JS_EXCEPTION`, `HTTP_ERROR`, `NETWORK_FAILED` | |

A single fast CDP evaluation collects raw layout facts, and all bug classification and 2D AABB intersection math run deterministically in pure Blood.

## Ground rules

Every version keeps to these invariants:

- Chrome stays strictly headless (`--headless=new`). No window opens, no Dock icon bounces, and nothing steals focus.
- It uses an isolated temporary profile (`0700`), never your personal browser profile.
- Chrome's debug port binds strictly to `127.0.0.1` on an ephemeral port.
- Every logical `--session` gets its own isolated CDP `Target.createBrowserContext` (separate cookies, `localStorage`, viewport, console, and network ring buffers).
- `Authorization`, `Bearer`, `Cookie`, `Set-Cookie`, `X-API-Key`, and `input[type=password]` values are redacted across all CLI, MCP, console, and network outputs.
- `BVIEW_OFF=1` acts as an instant kill switch (`exit 78` in CLI, `{"bypassed":true}` in MCP, zero Chrome spawns).

## Commands

```sh
# Pool lifecycle
bview up | down | status | doctor [--json]

# Navigation, ultra-compact map, and multi-viewport visual QA
bview open <url> [--session ID] [--viewport desktop|iphone15|WxH] [--json]
bview nav <url> [--session ID] [--json]
bview map [<url>] [--session ID] [--viewport ...] [--json]
bview check [<url>] [--viewports desktop,iphone15] [--session ID] [--json]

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

# Dedicated stdio JSON-RPC 2.0 MCP server & adversarial self-test suite
bview mcp
bview torture-check --all [--json]
```

## Measured numbers

Verified on Apple Silicon macOS with release build (`1.3 MB` native binary):

- **Daemon idle RSS:** `2.80 MB` (`2,864 KB`)
- **Token/byte compression:** `69,273 B` SPA DOM → `483 B` `bview map` (`-99.30%`), `366 B` `bview check` (`-99.47%`)
- **Planted bug precision:** `15/15` bugs caught, `0/5` false positives (`568 ms`)
- **10-agent concurrency:** `10/10` isolated contexts simultaneously (`5 desktop` + `5 iphone15`), `0` leaks, `0` zombie targets (`1,031 ms`)
- **Mobile toolbar clip check (`390×844`):** `275 ms` (`< 1 s`)
- **Adversarial torture suite:** `6/6 PASS`, `0` leftover Chrome processes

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
