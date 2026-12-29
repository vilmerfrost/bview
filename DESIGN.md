# bview Design

`bview` is a pure-Blood (`0.0.26`) headless browser pool, CDP client, compact DOM mapper, deterministic geometry visual-QA engine, and stdio MCP server. It requires only a locally installed Chrome or Chromium binary—zero Node, zero Playwright, and zero Python.

## Module Architecture

| File | Responsibility |
|---|---|
| `types.blood` | Shared `@derive(std.Json)` schemas, viewport presets (`desktop`, `iphone15`, `tablet`, `WxH`), kill-switch detection (`BVIEW_OFF`), and byte-level secret redaction (`Authorization`, `Bearer`, `Basic`, `Cookie`, `Set-Cookie`, `X-API-Key`, password fields). |
| `cdp.blood` | Pure-Blood HTTP/1.1 loopback client (`GET /json/version`), RFC 6455 WebSocket client (client masking, 7/16/64-bit lengths, fragmented message reassembly, Ping/Pong, clean Close, `std.sys.Poll` read timeouts), and flattened-session CDP JSON-RPC multiplexer with per-session bounded ring buffers (`200` console + `200` network entries). |
| `chrome_pool.blood` | Cross-platform Chrome/Chromium auto-discovery (`BVIEW_CHROME_BIN`, macOS app bundles, Linux `PATH`), `0700` isolated temp `--user-data-dir`, headless launch strictly on `127.0.0.1:0` via `DevToolsActivePort`, graceful `Browser.close` + process-group abort cleanup, and authenticated loopback daemon IPC. |
| `geometry.blood` | Compact interactive DOM extractor (`EXTRACT_MAP_JS`), raw geometry probe (`EXTRACT_GEOM_JS`), stable integer ref map builder, and pure-Blood deterministic bug classifier (`classify_geometry_bugs`) implementing exact 2D AABB overlap math and zero-FP exemptions. |
| `check.blood` | Isolated session lifecycle (`Target.createBrowserContext`, `Target.createTarget`, `Target.attachToTarget(flatten=true)`, `Emulation.setDeviceMetricsOverride`), parallel multi-viewport runner (`std.tasks.par_map`), and interactive actions (`click`, `fill`, `type`, `press`, `wait`, `eval`, `screenshot`). |
| `upload.blood` | Validates local files and target arguments, applies the `bsafe` fence, resolves paths before RPC and selects files with `DOM.setFileInputFiles` on the resolved node. |
| `daemon.blood` | Lightweight detached background daemon (`bview __daemon`, ~2.8 MB RSS) owning one shared headless Chrome process, mapping logical `session_id`s to isolated CDP contexts, caching per-session `ref -> selector` tables, and auto-reaping idle contexts after TTL (`BVIEW_SESSION_TTL_SEC`, default `300s`). |
| `mcp.blood` | Dedicated newline-delimited stdio JSON-RPC 2.0 MCP server (`bview mcp`) exposing 21 tools with a `tools/list` reply under 6,144 bytes for a one-digit ID. |
| `recovery.blood` | Recovery JSON for failed click, fill, upload and check actions: error codes, sign-in detection, ref-preserving re-map and pure-Blood ranking of the top 3 `suggested_refs`. |
| `visual.blood` | Visual baselines (`--save-baseline`, `--baseline DIR`, `--diff-only`): pure-Blood pixel verdict, exact bounding box, outline and crop. Chrome's WebP encoder writes the one image, in a blank tab so the page's Content-Security-Policy cannot block it. |
| `torture.blood` | Built-in loopback HTTP/1.1 fixture server and 40-case real headless Chrome verification suite (`bview torture-check --all`). |
| `main.blood` | CLI parser, human & `--json` output formatters, kill-switch fast-path (`exit 78`), and daemon auto-start dispatch. |

## Isolation & Concurrency Model

1. **Single Shared Chrome, N Isolated Contexts:** One `--headless=new` browser process runs bound to `127.0.0.1:<ephemeral>`. Each logical session allocates an independent `Target.createBrowserContext({ disposeOnDetach: true })`, yielding completely isolated cookies, `localStorage`, `sessionStorage`, viewport metrics, and console/network event ring buffers.
2. **Parallel Multi-Viewport Sweeps:** `bview check <url> --viewports desktop,iphone15` opens independent browser-level WebSocket connections to the shared Chrome debugger endpoint across `std.tasks.par_map`, giving zero head-of-line blocking across concurrent viewports and agents.
3. **Zero-Orphan Lifecycle:** Every standalone `ChromeInstance` and daemon shutdown sequence calls `Browser.close` over CDP, waits briefly for graceful exit, aborts the process group (`own_group: true`) if still alive, and removes the temporary `--user-data-dir`.
4. **Daemon lifetime.** The launcher retains its child until the first successful status RPC. The daemon checks Chrome with `try_wait` on its 250 ms poll loop. Idle shutdown requires 30 minutes without work, sessions or a running audit. Cleanup respects `start.lock` and removes dead owners' profiles after terminating matching Chrome processes. Component and optimization model downloads are disabled.
5. **CDP completion.** The version probe stops at the declared HTTP body length. Document responses leave the network wait set because a cross-site frame can finish in another session. Page readiness still requires a complete document. Dialog dismissal uses a new command ID without a nested receive loop. The original caller keeps its reply.
6. **Action results.** Clients resolve filesystem paths before IPC. A fill and its optional MCP key press share a single session checkout. A probe timeout preserves the target. An evaluation exception fails the action. Async cancellation verifies a running job and matches its worker command and run directory before signalling.

## Pure-Blood Geometry Engine & Zero-FP Rules

The page evaluation script only collects raw DOM coordinates, scroll/client box sizes, computed overflow/position/z-index styles, image load status, and `document.elementFromPoint` center-hit metadata. All classification runs in pure Blood:

- **`CLIPPED`:** Flags `scrollWidth > clientWidth + 2` or `scrollHeight > clientHeight + 2` on text/interactive controls while exempting intentional `text-overflow: ellipsis` inside table/list cells, `overflow: auto|scroll` containers, and text inputs.
- **`HORIZONTAL_OVERFLOW`:** Compares leaf elements against `min(window.innerWidth, screen.width)` (catching mobile viewport expansion too) while exempting descendants of intentional `overflow-x: auto|scroll` horizontal scrollers.
- **`OVERLAP`:** Computes exact 2D AABB intersections across visible interactive non-ancestor pairs (`iw > 2 && ih > 2` and overlap ratio `>= 5%`), exempting intentional modal-vs-background layers.
- **`OCCLUDED`:** Detects non-interactive overlays (e.g., sticky headers/footers/banners) intercepting the center point of an interactive control while exempting open `[role="dialog"]` / `[aria-modal="true"]` modals and backdrops.
- **`BROKEN_IMAGE` / `ZERO_SIZE_INTERACTIVE`:** Flags visible `<img>` with `complete && naturalWidth == 0` and visible interactive controls with `width <= 0 || height <= 0`, ignoring `display: none` / `visibility: hidden` / `opacity: 0` elements.
- **Runtime & Network:** Captures `Runtime.consoleAPICalled(type="error")`, `Runtime.exceptionThrown`, `Network.responseReceived(status >= 400)`, and non-canceled `Network.loadingFailed`.

## Security Invariants

- **Loopback-only CDP:** `parse_ws_url` rejects any host other than `127.0.0.1` or `localhost`. Daemon IPC binds exclusively to `127.0.0.1:0` and requires a per-run 128-bit random hex auth token stored in `<state_dir>/state.json` (`0700` dir).
- **Automatic Redaction:** `redact_text` scrubs `Bearer <tok>`, `Basic <tok>`, `Authorization:`, `Cookie:`, `Set-Cookie:`, `X-API-Key:`, `X-Auth-Token:`, and `password=`/`api_key=`/`session=` query/log parameters before data enters ring buffers or leaves CLI/MCP stdout. `EXTRACT_MAP_JS` and `EXTRACT_GEOM_JS` never read `.value` on `input[type=password]`.
- **Kill Switch (`BVIEW_OFF=1`):** Short-circuits before Chrome discovery or daemon launch—CLI exits `78`, MCP tool calls return `{"bypassed":true}`.
