# bview Benchmarks

All numbers below were measured directly on Apple Silicon macOS with the Blood `0.0.25` release build (`blood build --release -o ./bview`) driving real `--headless=new` Chrome over loopback `127.0.0.1`.

## Footprint & Warm Latency

| Metric | Measured Value | Target |
|---|---|---|
| Release binary size (`./bview`) | `1.3 MB` | Zero Node / Playwright / Python |
| Idle daemon RSS (`bview __daemon`) | `2.80 MB` (`2,864 KB`) | `< 8 MB` |
| Warm session `bview map` latency | `1 ms` | `< 5 ms` |
| Leftover Chrome processes after exit | `0` | `0` |

## Token / Byte Compression (`token_compression_95pct`)

Fixture: realistic bloated modern SPA (`> 40 KB` nested wrapper `<div>`s, utility classes, inline `<svg><path>` icons, and 11 interactive controls).

| Representation | Size (bytes) | Reduction vs Raw DOM |
|---|---:|---:|
| Raw DOM (`outerHTML`) | `69,273 B` | baseline |
| `bview map` compact text | `483 B` | **`-99.30%`** |
| `bview check` JSON receipt | `366 B` | **`-99.47%`** |

## Adversarial Torture Suite (`./bview torture-check --all`)

Measured across two consecutive runs (warm run: `8,969 ms` total; cold-cache run: `11,452 ms` total):

| # | Check | Warm Time | Result | Verified Outcome |
|---|---|---:|---|---|
| 1 | `concurrent_10_agent_isolation` | `1,031 ms` | PASS | 10/10 isolated contexts (5 desktop + 5 iphone15), 0 leaks, 0 zombies |
| 2 | `planted_15_bugs_5_traps_zero_fp` | `568 ms` | PASS | 15/15 planted bugs caught (`clip=3, h_ovf=2, occ=2, ovl=2, img=1, zero=1, con=1, exc=1, http=2`), 0/5 false positives |
| 3 | `token_compression_95pct` | `294 ms` | PASS | `69,273 B` → `483 B` map (`-99.30%`), `366 B` check (`-99.47%`), 11 refs |
| 4 | `interactive_flow_and_mcp` | `1,787 ms` | PASS | Full `open → map → fill --ref → click --ref → wait → check` + real stdio JSON-RPC MCP round-trip |
| 5 | `killswitch_and_secret_redaction` | `280 ms` | PASS | `BVIEW_OFF=1` CLI `exit 78` + MCP `{"bypassed":true}` (0 Chrome spawns) + 100% password/Bearer/Cookie/API-Key redacted |
| 6 | `dogfood_mobile_toolbar_clip` | `275 ms` | PASS | Caught `#btn-snip` overflow at `390×844` (`iphone15`) in `< 1 s` |

## Reproduce Locally

```sh
blood build --release -o ./bview
./bview torture-check --all
```
