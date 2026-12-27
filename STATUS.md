# bview Status

**Current Version:** `0.1.0` (Blood `0.0.25`)  
**Scope Completed:** Slice 1 + Slice 2 + Slice 3 + 10/10 Adversarial Torture Suite

## Completed Capabilities

### Slice 1 — Invisible Multi-Agent Chrome Pool + Pure-Blood CDP + CLI + MCP
- [x] Auto-detection of Chrome/Chromium/Brave/Edge on macOS and Linux (`BVIEW_CHROME_BIN` override).
- [x] Single shared background `--headless=new` browser strictly on `127.0.0.1:<ephemeral>` with `0700` isolated `--user-data-dir`.
- [x] Lightweight detached Blood daemon (`bview up`, `bview down`, `bview status`, `bview doctor`) with idle context TTL reaping and zero-orphan cleanup.
- [x] Pure-Blood HTTP/1.1 + RFC 6455 WebSocket client (masking, extended lengths, fragmentation, ping/pong, close) + flattened CDP JSON-RPC multiplexer.
- [x] Per-session `Target.createBrowserContext` isolation (cookies, `localStorage`, viewport, bounded console & network ring buffers).
- [x] Dedicated stdio JSON-RPC 2.0 MCP server exposing all 13 tools (`bview_check`, `bview_map`, `bview_open`, `bview_click`, `bview_fill`, `bview_wait`, `bview_console`, `bview_network`, `bview_sessions`, `bview_close`, `bview_doctor`, `bview_login`, `bview_auth_clone`).
- [x] Global kill switch (`BVIEW_OFF=1`) and automatic secret/password redaction across all outputs and logs.

### Slice 2 — Compact Interactive Map + Pure-Blood Geometry & Visual-QA Engine
- [x] Ultra-compact interactive map (`bview map`) with stable integer refs (`[1]`, `[2]`, ...) cached per session for `<5 ms` `--ref` clicks and fills (`-99.3%` bytes on bloated SPA fixtures).
- [x] Pure-Blood deterministic geometry & QA bug classifier (`CLIPPED`, `HORIZONTAL_OVERFLOW`, `OVERLAP`, `OCCLUDED`, `BROKEN_IMAGE`, `ZERO_SIZE_INTERACTIVE`, `CONSOLE_ERROR`, `JS_EXCEPTION`, `HTTP_ERROR`, `NETWORK_FAILED`).
- [x] Zero-false-positive exemptions for `overflow-x: auto|scroll` carousels, `text-overflow: ellipsis` table/list cells, `display: none` hidden nodes, non-overlapping sticky headers, and open modal dialogs with backdrops.
- [x] Parallel multi-viewport sweeps (`--viewports desktop,iphone15`) returning a single compact JSON receipt.

### Slice 3 — Safe Stress Tester + Pure-Blood PNG Diff/Annotate + Zero-Knowledge 1Password Blind Login + Live Visual Watcher
- [x] **Pillar 3A (`load.blood`):** Pure-Blood virtual-user stress tester (`--mode http` for `50–100+` concurrent users in `<20 MB` RSS; `--mode browser` for parallel isolated Chrome contexts), strict loopback-only default safety lock (`--confirm-remote` / `load-allowlist.toml`), and automatic circuit breaker (`--max-error-pct`, default `15%`).
- [x] **Pillar 3B (`png_diff.blood`):** Pure-Blood PNG decoder/encoder (IHDR/PLTE/tRNS/IDAT/IEND + RFC 1950/1951 zlib + None/Sub/Up/Average/Paeth scanline filters + IEEE CRC32), exact pixel-diff with merged changed-region bounding boxes (`bview diff --out`), and crisp `#F43F5E` crimson bug annotation (`bview check --annotate`).
- [x] **Pillar 3C (`vault_login.blood`):** Zero-knowledge 1Password blind login (`bview login` + `bview_login` MCP) with strict `0600` allowlist enforcement, live CDP `window.location.origin` verification, CDP `Input.insertText` injection, immediate buffer zeroization, `blind_locked` eval/redaction guard, and `<5 ms` pure-RAM `bview auth-clone` (`bview_auth_clone` MCP).
- [x] **Pillar 3D (`watch.blood`):** Live background visual QA watcher (`bview watch`) tracking `.vue/.ts/.tsx/.js/.jsx/.css/.html/.svelte` edits, running cache-bypassed warm re-checks in `<500 ms`, and atomically writing `watch_status.json` while honoring `BVIEW_OFF=1`.

## Verification Gate

- `blood check`: PASS (`0` errors)
- `blood lint`: PASS (`0` findings)
- `blood test`: PASS (`11/11` unit tests passing)
- `blood build --release -o ./bview`: PASS (`1.8 MB` native binary)
- `./bview torture-check --all`: PASS (`10/10` real headless Chrome checks, `0` leftover Chrome processes)
