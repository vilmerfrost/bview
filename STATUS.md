# bview Status

**Current Version:** `0.1.0` (Blood `0.0.25`)  
**Scope Completed:** Slice 1 + Slice 2 + 6/6 Adversarial Torture Suite

## Completed Capabilities

### Slice 1 — Invisible Multi-Agent Chrome Pool + Pure-Blood CDP + CLI + MCP
- [x] Auto-detection of Chrome/Chromium/Brave/Edge on macOS and Linux (`BVIEW_CHROME_BIN` override).
- [x] Single shared background `--headless=new` browser strictly on `127.0.0.1:<ephemeral>` with `0700` isolated `--user-data-dir`.
- [x] Lightweight detached Blood daemon (`bview up`, `bview down`, `bview status`, `bview doctor`) with idle context TTL reaping and zero-orphan cleanup.
- [x] Pure-Blood HTTP/1.1 + RFC 6455 WebSocket client (masking, extended lengths, fragmentation, ping/pong, close) + flattened CDP JSON-RPC multiplexer.
- [x] Per-session `Target.createBrowserContext` isolation (cookies, `localStorage`, viewport, bounded console & network ring buffers).
- [x] Full CLI command surface (`up`, `down`, `status`, `doctor`, `open`, `nav`, `map`, `check`, `click`, `fill`, `type`, `press`, `wait`, `eval`, `console`, `network`, `screenshot`, `sessions`, `close`, `torture-check`, `mcp`).
- [x] Dedicated stdio JSON-RPC 2.0 MCP server exposing all 11 tools (`bview_check`, `bview_map`, `bview_open`, `bview_click`, `bview_fill`, `bview_wait`, `bview_console`, `bview_network`, `bview_sessions`, `bview_close`, `bview_doctor`).
- [x] Global kill switch (`BVIEW_OFF=1`) and automatic secret/password redaction across all outputs and logs.

### Slice 2 — Compact Interactive Map + Pure-Blood Geometry & Visual-QA Engine
- [x] Ultra-compact interactive map (`bview map`) with stable integer refs (`[1]`, `[2]`, ...) cached per session for `<5 ms` `--ref` clicks and fills (`-99.3%` bytes on bloated SPA fixtures).
- [x] Pure-Blood deterministic geometry & QA bug classifier (`CLIPPED`, `HORIZONTAL_OVERFLOW`, `OVERLAP`, `OCCLUDED`, `BROKEN_IMAGE`, `ZERO_SIZE_INTERACTIVE`, `CONSOLE_ERROR`, `JS_EXCEPTION`, `HTTP_ERROR`, `NETWORK_FAILED`).
- [x] Zero-false-positive exemptions for `overflow-x: auto|scroll` carousels, `text-overflow: ellipsis` table/list cells, `display: none` hidden nodes, non-overlapping sticky headers, and open modal dialogs with backdrops.
- [x] Parallel multi-viewport sweeps (`--viewports desktop,iphone15`) returning a single compact JSON receipt.

## Verification Gate

- `blood check`: PASS (`0` errors)
- `blood lint`: PASS (`0` findings)
- `blood test`: PASS (`7/7` unit tests passing)
- `blood build --release -o ./bview`: PASS (`1.3 MB` native binary)
- `./bview torture-check --all`: PASS (`6/6` real headless Chrome checks, `0` leftover Chrome processes)
