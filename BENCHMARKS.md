# bview Benchmarks

All numbers below were measured directly on Apple Silicon macOS with the Blood `0.0.25` release build (`blood build --release -o ./bview`) driving real `--headless=new` Chrome over loopback `127.0.0.1`.

## Footprint & Core Latency

| Metric | Measured Value | Target |
|---|---|---|
| Release binary size (`./bview`) | `1.8 MB` | Zero Node / Playwright / ImageMagick / Python |
| Idle daemon RSS (`bview __daemon`) | `2.91 MB` (`2,976 KB`) | `< 8 MB` |
| 50-user HTTP load test RSS | `10.45 MB` | `< 20 MB` |
| 50-user HTTP load throughput | `31,126.0 req/s` (`p50=1.54 ms`, `p95=1.85 ms`, `p99=2.97 ms`) | High-throughput safe loopback swarm |
| Pure-Blood PNG pixel-diff (`1440×900`) | `3 ms` | Pure Blood, zero external image tools |
| RAM-only `bview auth-clone` (`5` worker contexts) | `2 ms` | `< 25 ms` (hot path `< 5 ms`) |
| Live `bview watch` CSS regression re-check | `197 ms` | `< 500 ms` |
| Leftover Chrome processes after exit | `0` | `0` |

## Token / Byte Compression (`token_compression_95pct`)

Fixture: realistic bloated modern SPA (`> 40 KB` nested wrapper `<div>`s, utility classes, inline `<svg><path>` icons, and 11 interactive controls).

| Representation | Size (bytes) | Reduction vs Raw DOM |
|---|---:|---:|
| Raw DOM (`outerHTML`) | `69,273 B` | baseline |
| `bview map` compact text | `483 B` | **`-99.30%`** |
| `bview check` JSON receipt | `366 B` | **`-99.47%`** |

## Adversarial Torture Suite (`./bview torture-check --all`)

Total end-to-end suite time: **`18,156 ms`** (`10/10 PASS`, `0` leftover Chrome processes):

| # | Check | Time | Result | Verified Outcome |
|---|---|---:|---|---|
| 1 | `concurrent_10_agent_isolation` | `920 ms` | PASS | `10/10` isolated contexts (`5 desktop` + `5 iphone15`), `0` leaks, `0` zombies |
| 2 | `planted_15_bugs_5_traps_zero_fp` | `554 ms` | PASS | `15/15` planted bugs caught (`clip=3, h_ovf=2, occ=2, ovl=2, img=1, zero=1, con=1, exc=1, http=2`), `0/5` false positives |
| 3 | `token_compression_95pct` | `275 ms` | PASS | `69,273 B` → `483 B` map (`-99.30%`), `366 B` check (`-99.47%`), `11` refs |
| 4 | `interactive_flow_and_mcp` | `1,788 ms` | PASS | Full `open → map → fill --ref → click --ref → wait → check` + real stdio JSON-RPC MCP round-trip |
| 5 | `killswitch_and_secret_redaction` | `272 ms` | PASS | `BVIEW_OFF=1` CLI `exit 78` + MCP `{"bypassed":true}` (`0` Chrome spawns) + 100% password/Bearer/Cookie/API-Key redacted |
| 6 | `dogfood_mobile_toolbar_clip` | `270 ms` | PASS | Caught `#btn-snip` overflow at `390×844` (`iphone15`) in `< 1 s` |
| 7 | `load_stress_50_users_and_circuit_breaker` | `1,369 ms` | PASS | Remote refused; `50`-VU HTTP `15,563` reqs @ `31,126.0 req/s` (`p50=1.54ms`, `p95=1.85ms`, `p99=2.97ms`, `10.45 MB` RSS); `10`-VU browser `10/10` (`p95=241.38ms`); circuit breaker tripped on `500`s |
| 8 | `pure_blood_png_diff_and_crimson_annotate` | `1,375 ms` | PASS | Identical `0.00%`; `12px` shift `0.129%` (`1,673 px`, exact box `40,40 152×40`, `3 ms` diff); `784 px` crimson box on `diff --out` + `1,080 px` crimson box on `check --annotate` |
| 9 | `zero_knowledge_1password_blind_login_and_auth_clone` | `4,140 ms` | PASS | `0644` refused; wrong-origin refused; CLI + MCP `bview_login` OK; `eval` exfil blocked; `auth-clone` to `5` workers in `2 ms` (`5/5 AUTH_OK`); `0` canary/cookie leaks |
| 10 | `live_watch_visual_regression` | `2,229 ms` | PASS | Initial `ok=true` → CSS clip edit flipped `ok=false` (`bugs=1`, `197 ms` re-check) → CSS revert flipped `ok=true`; `0` orphan Chrome processes |

## Reproduce Locally

```sh
blood build --release -o ./bview
./bview torture-check --all
```
