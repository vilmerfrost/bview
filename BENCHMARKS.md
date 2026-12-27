# bview Benchmarks

All numbers below were measured directly on Apple Silicon macOS with the Blood `0.0.25` release build (`blood build --release -o ./bview`) driving real `--headless=new` Chrome over loopback `127.0.0.1`.

## Footprint & Core Latency

| Metric | Measured Value | Target |
|---|---|---|
| Release binary size (`./bview`) | `3.0 MB` | Pure Blood, zero Node / Playwright / ImageMagick / Python |
| 50-user HTTP load test RSS | `11.53 MB` | `< 20 MB` |
| 50-user HTTP load throughput | `28,774.0 req/s` (`p50=1.67 ms`, `p95=2.25 ms`, `p99=2.91 ms`) | High-throughput safe loopback swarm |
| Pure-Blood PNG pixel-diff (`1440×900`) | `3 ms` | Pure Blood, zero external image tools |
| RAM-only `bview auth-clone` (`5` worker contexts) | `1 ms` | `< 25 ms` (hot path `< 5 ms`) |
| Live `bview watch` CSS regression re-check | `342 ms` | `< 500 ms` |
| Subcommand `--help` latency | `1–2 ms` | `< 20 ms`, `0` Chrome spawns |
| Missing/crashing Chrome fail-fast | `1 ms` / `59 ms` | `< 1,000 ms` |
| Leftover Chrome processes after exit | `0` | `0` |

## Honest Total-JSON Token / Byte Compression (`token_compression_95pct`)

Fixture: realistic bloated modern SPA (`> 40 KB` nested wrapper `<div>`s, utility classes, inline `<svg><path>` icons, and 11 interactive controls). `bytes_saved_pct` is computed against the **actual total JSON response bytes**.

| Representation | Total JSON Size (bytes) | Reduction vs Raw DOM |
|---|---:|---:|
| Raw DOM (`outerHTML`) | `69,273 B` | baseline |
| `bview map` compact JSON (`elements` omitted by default) | `729 B` | **`-98.94%`** |
| `bview check` JSON receipt | `648 B` | **`-99.06%`** |

## Adversarial Torture Suite (`./bview torture-check --all`)

Total end-to-end suite time: **`37,361 ms`** (`17/17 PASS`, `0` leftover Chrome processes):

| # | Check | Time | Result | Verified Outcome |
|---|---|---:|---|---|
| 1 | `concurrent_10_agent_isolation` | `1,168 ms` | PASS | `10/10` isolated contexts (`5 desktop` + `5 iphone15`), `0` leaks, `0` zombies |
| 2 | `planted_15_bugs_5_traps_zero_fp` | `867 ms` | PASS | `15/15` planted bugs caught (`clip=3, h_ovf=2, occ=2, ovl=2, img=1, zero=1, con=1, exc=1, http=2`), `0/5` false positives |
| 3 | `token_compression_95pct` | `413 ms` | PASS | `69,273 B` → `729 B` compact map JSON (`-98.94%`), `648 B` check JSON (`-99.06%`), `11` refs |
| 4 | `interactive_flow_and_mcp` | `2,068 ms` | PASS | Full `open → map → fill --ref → click --ref → wait → check` + real stdio JSON-RPC MCP round-trip |
| 5 | `killswitch_and_secret_redaction` | `461 ms` | PASS | `BVIEW_OFF=1` CLI `exit 78` + MCP `{"bypassed":true}` (`0` Chrome spawns) + 100% password/Bearer/Cookie/API-Key redacted |
| 6 | `dogfood_mobile_toolbar_clip` | `437 ms` | PASS | Caught `#btn-snip` overflow at `390×844` (`iphone15`) in `437 ms` |
| 7 | `load_stress_50_users_and_circuit_breaker` | `1,658 ms` | PASS | Remote refused; `50`-VU HTTP `14,387` reqs @ `28,774.0 req/s` (`p50=1.67ms`, `p95=2.25ms`, `p99=2.91ms`, `11.53 MB` RSS); `10`-VU browser `10/10` (`p95=487.6ms`); circuit breaker tripped on `500`s |
| 8 | `pure_blood_png_diff_and_crimson_annotate` | `1,820 ms` | PASS | Identical `0.00%`; `12px` shift `0.129%` (`1,673 px`, exact box `40,40 152×40`, `3 ms` diff); `832 px` crimson box on `diff --out` + `3,256 px` crimson callout+box on `check --annotate` |
| 9 | `zero_knowledge_1password_blind_login_and_auth_clone` | `5,946 ms` | PASS | `0644` refused; wrong-origin refused; CLI + MCP `bview_login` OK; `eval` exfil blocked; `auth-clone` to `5` workers in `1 ms` (`5/5 AUTH_OK`); `0` canary/cookie leaks |
| 10 | `live_watch_visual_regression` | `2,691 ms` | PASS | Initial `ok=true` → CSS clip edit flipped `ok=false` (`bugs=1`, `342 ms` re-check) → CSS revert flipped `ok=true`; `0` orphan Chrome processes |
| 11 | `field_regressions_8_fixes` | `2,938 ms` | PASS | `180 ms` img settle OK; input adornments `0` FP + real overlap caught; fixed auth-gate `0` OCCLUDED; multi-annotate `2` PNGs; `--help` `2ms/1ms`; `401` load `ok=true, errors=0`; TLS + MCP `bview_load` OK; fail-fast `1ms/59ms` |
| 12 | `login_show_button_and_wrong_password` | `2,315 ms` | PASS | `"Show password"` skipped (`0` clicks); wrong-password → `logged_in=false`, field cleared, screenshot masked (`12,240 px` redaction rect); valid login → `logged_in=true`, pre-login `401` auto-cleared |
| 13 | `delayed_load_settle_and_stuck_spinner` | `3,652 ms` | PASS | `1,200 ms` delayed SPA settled `ready=true` (`1,333 ms`); smart wait (`--gone-text`/`--text`/`--gone-selector`/`--url-contains`) OK; endless spinner failed `ready=false`, `STUCK_LOADING` (`994 ms`) |
| 14 | `empty_image_and_row_misalignment` | `395 ms` | PASS | Caught `EMPTY_IMAGE=1`, `BROKEN_IMAGE=1`, `ROW_MISALIGNMENT=1` (`#card-drift`) |
| 15 | `25_custom_checkboxes_sr_only_overlay_zero_fp_and_grouping` | `409 ms` | PASS | `0` false alarms across `25` custom checkboxes + `sr-only` + overlay buttons + offscreen items; `10` clipped rows collapsed into `1` grouped finding (`count=10`) |
| 16 | `existing_session_4_viewports_callout_annotations` | `2,670 ms` | PASS | Existing logged-in session swept across `1280x800,1440x900,1728x1117,1920x1080` → `4` viewport results, `4` callout PNGs (`4,020 px` crimson), `4` clean PNGs (`0 px` crimson), `1` grouped finding across `4` viewports |
| 17 | `whole_site_audit_signed_in_load_and_readonly_guard` | `5,540 ms` | PASS | `bview audit` `3×2` (`6` annotated + `6` clean PNGs, baseline repeat `0` `new_bugs`); signed-in `bview load --session` `6,040` `200 OK` (`0` `401`s vs unauth `401`, `0` cookie leaks); `--read-only` blocked `"Delete Account"` & allowed `"View Profile"` |

## Reproduce Locally

```sh
blood build --release -o ./bview
./bview torture-check --all
```
