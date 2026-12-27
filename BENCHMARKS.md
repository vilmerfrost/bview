# bview Benchmarks

All numbers below were measured directly on Apple Silicon macOS with the Blood `0.0.25` release build (`blood build --release -o ./bview`) driving real `--headless=new` Chrome over loopback `127.0.0.1`.

## Footprint & Core Latency

| Metric | Measured Value | Target |
|---|---|---|
| Release binary size (`./bview`) | `3.2 MB` | Pure Blood, zero Node / Playwright / ImageMagick / Python |
| 50-user HTTP load test RSS | `12.21 MB` | `< 20 MB` |
| 50-user HTTP load throughput | `31,974.0 req/s` (`p50=1.50 ms`, `p95=1.77 ms`, `p99=2.84 ms`) | High-throughput safe loopback swarm |
| Pure-Blood PNG pixel-diff (`1440×900`) | `3 ms` | Pure Blood, zero external image tools |
| RAM-only `bview auth-clone` (`5` worker contexts) | `4 ms` | `< 25 ms` (hot path `< 5 ms`) |
| Live `bview watch` CSS regression re-check | `308 ms` | `< 500 ms` |
| Subcommand `--help` latency | `1–2 ms` | `< 20 ms`, `0` Chrome spawns |
| Missing/crashing Chrome fail-fast | `2 ms` / `148 ms` | `< 1,000 ms` |
| Compact 2-page × 4-viewport audit JSON | `6,908 B` | `< 10 KB` (with `0600` `raw_bugs_path` sidecar) |
| Leftover Chrome processes after exit | `0` | `0` |

## Honest Total-JSON Token / Byte Compression (`token_compression_95pct`)

Fixture: realistic bloated modern SPA (`> 40 KB` nested wrapper `<div>`s, utility classes, inline `<svg><path>` icons, and 11 interactive controls). `bytes_saved_pct` is computed against the **actual total JSON response bytes**.

| Representation | Total JSON Size (bytes) | Reduction vs Raw DOM |
|---|---:|---:|
| Raw DOM (`outerHTML`) | `69,273 B` | baseline |
| `bview map` compact JSON (`elements` omitted by default) | `729 B` | **`-98.94%`** |
| `bview check` JSON receipt | `832 B` | **`-98.79%`** |

## Adversarial Torture Suite (`./bview torture-check --all`)

Total end-to-end suite time: **`47,444 ms`** (`20/20 PASS`, `0` leftover Chrome processes):

| # | Check | Time | Result | Verified Outcome |
|---|---|---:|---|---|
| 1 | `concurrent_10_agent_isolation` | `1,145 ms` | PASS | `10/10` isolated contexts (`5 desktop` + `5 iphone15`), `0` leaks, `0` zombies |
| 2 | `planted_15_bugs_5_traps_zero_fp` | `829 ms` | PASS | `15/15` planted bugs caught (`clip=3, h_ovf=2, occ=2, ovl=2, img=1, zero=1, con=1, exc=1, http=2`), `0/5` false positives |
| 3 | `token_compression_95pct` | `428 ms` | PASS | `69,273 B` → `729 B` compact map JSON (`-98.94%`), `832 B` check JSON (`-98.79%`), `11` refs |
| 4 | `interactive_flow_and_mcp` | `2,023 ms` | PASS | Full `open → map → fill --ref → click --ref → wait → check` + real stdio JSON-RPC MCP round-trip |
| 5 | `killswitch_and_secret_redaction` | `431 ms` | PASS | `BVIEW_OFF=1` CLI `exit 78` + MCP `{"bypassed":true}` (`0` Chrome spawns) + 100% password/Bearer/Cookie/API-Key redacted |
| 6 | `dogfood_mobile_toolbar_clip` | `406 ms` | PASS | Caught `#btn-snip` overflow at `390×844` (`iphone15`) in `406 ms` |
| 7 | `load_stress_50_users_and_circuit_breaker` | `1,560 ms` | PASS | Remote refused; `50`-VU HTTP `15,987` reqs @ `31,974.0 req/s` (`p50=1.50ms`, `p95=1.77ms`, `p99=2.84ms`, `12.21 MB` RSS); `10`-VU browser `10/10` (`p95=414.6ms`); circuit breaker tripped on `500`s |
| 8 | `pure_blood_png_diff_and_crimson_annotate` | `1,733 ms` | PASS | Identical `0.00%`; `12px` shift `0.129%` (`1,673 px`, exact box `40,40 152×40`, `3 ms` diff); `832 px` crimson box on `diff --out` + `3,256 px` crimson callout+box on `check --annotate` |
| 9 | `zero_knowledge_1password_blind_login_and_auth_clone` | `5,972 ms` | PASS | `0644` refused; wrong-origin refused; CLI + MCP `bview_login` OK; `eval` exfil blocked; `auth-clone` to `5` workers in `4 ms` (`5/5 AUTH_OK`); `0` canary/cookie leaks |
| 10 | `live_watch_visual_regression` | `2,659 ms` | PASS | Initial `ok=true` → CSS clip edit flipped `ok=false` (`bugs=1`, `308 ms` re-check) → CSS revert flipped `ok=true`; `0` orphan Chrome processes |
| 11 | `field_regressions_8_fixes` | `2,864 ms` | PASS | `180 ms` img settle OK; input adornments `0` FP + real overlap caught; fixed auth-gate `0` OCCLUDED; multi-annotate `2` PNGs; `--help` `2ms/1ms`; `401` load `ok=true, errors=0`; TLS + MCP `bview_load` OK; fail-fast `2ms/148ms` |
| 12 | `login_show_button_and_wrong_password` | `2,271 ms` | PASS | `"Show password"` skipped (`0` clicks); wrong-password → `logged_in=false`, field cleared, screenshot masked (`12,240 px` redaction rect); valid login → `logged_in=true`, pre-login `401` auto-cleared |
| 13 | `delayed_load_settle_and_stuck_spinner` | `3,629 ms` | PASS | `1,200 ms` delayed SPA settled `ready=true, status="pass"` (`1,361 ms`); smart wait (`--gone-text`/`--text`/`--gone-selector`/`--url-contains`) OK; endless spinner failed `ready=false`, `STUCK_LOADING` (`970 ms`) |
| 14 | `empty_image_and_row_misalignment` | `395 ms` | PASS | Caught `EMPTY_IMAGE=1`, `BROKEN_IMAGE=1`, `ROW_MISALIGNMENT=1` (`#card-drift`) |
| 15 | `25_custom_checkboxes_sr_only_overlay_zero_fp_and_grouping` | `401 ms` | PASS | `0` false alarms across `25` custom checkboxes + `sr-only` + overlay buttons + offscreen items; `10` clipped rows collapsed into `1` grouped finding (`count=10`) |
| 16 | `existing_session_4_viewports_callout_annotations` | `2,634 ms` | PASS | Existing logged-in session swept across `1280x800,1440x900,1728x1117,1920x1080` → `4` viewport results, `4` callout PNGs (`4,020 px` crimson), `4` clean PNGs (`0 px` crimson), `1` grouped finding across `4` viewports |
| 17 | `whole_site_audit_signed_in_load_and_readonly_guard` | `5,404 ms` | PASS | `bview audit` `3×2` (`6` annotated + `6` clean PNGs, baseline repeat `0` `new_bugs`); signed-in `bview load --session` `6,688` `200 OK` (`0` `401`s vs unauth `401`, `0` cookie leaks); `--read-only` blocked `"Delete Account"` & allowed `"View Profile"` |
| 18 | `lost_session_offline_and_login_status` | `2,237 ms` | PASS | Missing/closed sessions → `status="session_lost"`, `error_code="session_lost"` (`0` silent `about:blank`); offline URL → `status="network_error"` (`ERR_CONNECTION_REFUSED`, `ready=false`); `login-status` CLI + MCP `logged_in=true` (`0` leaks, `60 s` login IPC timeout) |
| 19 | `checkbox_pseudo_thumbnail_lazy_zero_fp_and_placeholder` | `802 ms` | PASS | `78` pseudo-`::after` checkboxes + `17` `6 px`-overflow thumbnails + offscreen `loading="lazy"` broken images → `0` false alarms (`status="pass"`); `--detect-placeholders` caught `1` `EMPTY_PLACEHOLDER` (`#blank-thumb-slot`, `medium`) |
| 20 | `compact_audit_unique_counts_grouped_labels_and_ok_percentiles` | `7,457 ms` | PASS | `bview audit` `2×4` compact `6,908 B` (`< 10 KB`), `0600` `raw_bugs_path`, `unique_bug_count=6` (`60` instances), `settle_capped=true`, once-per-page `page_load_ms`, `CLIP x10` non-overlapping callout PNG, `> 120`-char query truncated, `304` hidden; `bview load` `ok_p95_ms=0.38 ms` vs `p99_ms=121.21 ms` (`24` timeouts, `p99_capped=true`) |

## Reproduce Locally

```sh
blood build --release -o ./bview
./bview torture-check --all
```
