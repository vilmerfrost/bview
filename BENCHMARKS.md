# bview Benchmarks

## 1.6.0

Linux x86_64, 8 vCPU, medians. "Before" is the same source with the old code path.

| Measurement | Before | 1.6.0 |
|---|---:|---:|
| Open a page that polls every 150 ms, default settle against `--ignore-polling` | 5,602 ms | 331 ms |
| Open a new session (25 runs, five setup commands in one write) | 222 ms | 194 ms |
| `bview diff --out`, 2880x1800 (8 runs, table CRC-32 and chunk copies) | 199 ms | 180 ms |
| TLS 1.3 connect to a local server (3 runs, `tls.Unaudited` against AWS-LC) | 6.1-11.8 ms | 3.7-5.4 ms |
| `bview console` round trip | 45.9 ms | 46.4 ms |
| Release binary (AWS-LC adds 2.26 MB) | 6,425,032 B | 8,690,776 B |

The full `tools/list` reply with ID 1 and newline is 6,099 bytes for 23 tools, within the 6,144-byte budget.

## 1.5.3 startup and MCP

Three isolated `bview up --json` runs per build on Apple Silicon took 1,310, 1,180 and 1,230 ms on 1.5.2 and 410, 280 and 290 ms on 1.5.3. Each run used a fresh Chrome profile. Linux x86_64 took 1,460, 1,440 and 1,550 ms on 1.5.2. Two sets of 1.5.3 runs took 540, 350 and 360 ms, then 760, 460 and 710 ms. The full MCP `tools/list` reply with ID 1 and newline grew from 6,034 to 6,052 bytes, within the 6,144-byte budget.

## Earlier measurements

All numbers below were measured directly on Apple Silicon macOS with the Blood `0.0.25` release build (`blood build --release -o ./bview`) driving real `--headless=new` Chrome over loopback `127.0.0.1`.

## Footprint & Core Latency

| Metric | Measured Value | Target |
|---|---|---|
| Release binary size (`./bview`) | `4.7 MB` (`4,976,034 B`) | Pure Blood, zero Node / Playwright / ImageMagick / Python |
| Razor-sharp WebP `report.html` (17 pages × 2 viewports, guaranteed `17/17` WebP slots + `/`→`/overview` redirect) | **`263,190 B`** (`257.0 KB`) | `< 880 KB` hard cap (all `17/17` pages embedded as crisp `1280 px` `q=82` WebP, `300%` zoom `1312→3840 px`) |
| Sharp WebP zoomable `report.html` (16 pages × 4 viewports, `html_report: true`, NO explicit `annotate`) | **`273,537 B`** (`267.1 KB`) | `< 850 KB` / `< 880 KB` hard cap (`64` full-HD sibling PNG pairs + `16` crisp `1280 px` `q=82` WebPs + zoom/pan lightbox) |
| Compact sandbox-ready `report.html` (2 pages × 2 viewports, WITH embedded `1280 px` WebPs) | **`74,640 B`–`87,041 B`** (`72.9–85.0 KB`) | `< 150 KB` (deduplicated `IMGS[]` WebP + opportunistic HD PNG upgrade + working `150–300%` zoom/pan lightbox) |
| Codebase UI+API route discovery (`bview discover`) | **`0–2 ms`** | `< 5 ms` across Vue/React/Next/FastAPI/Flask/custom Python/Azure (`host.json` `/api` prefix) |
| Async audit cancellation (`bview audit-cancel`) | **`64 ms`** | `< 100 ms` |
| 50-user HTTP Keep-Alive load test RSS | `12.9 MB` | `< 20 MB` |
| 50-user HTTP Keep-Alive load throughput | **`24,986–36,182 req/s`** (`p50=0.96–1.40 ms`, `p95=1.16–2.45 ms`, `p99=1.31–3.35 ms`) | High-throughput safe loopback swarm |
| Keep-Alive multi-URL connection reuse | `4` TCP connections for `602` requests across `2` URLs | Persistent worker socket reuse |
| Pure-Blood PNG pixel-diff (`1440×900`) | `4 ms` | Pure Blood, zero external image tools |
| RAM-only `bview auth-clone` (`5` worker contexts) | `3 ms` | `< 25 ms` |
| Live `bview watch` CSS regression re-check | `312 ms` | `< 500 ms` |
| Subcommand `--help` latency | `1–2 ms` | `< 20 ms`, `0` Chrome spawns |
| Missing/crashing Chrome fail-fast | `2 ms` / `66 ms` | `< 1,000 ms` |
| Compact 2-page × 4-viewport audit JSON | `7,871 B` | `< 10 KB` (with `0600` `raw_bugs_path` sidecar) |
| Leftover Chrome processes after exit | `0` | `0` |

## Honest Total-JSON Token / Byte Compression (`token_compression_95pct`)

Fixture: realistic bloated modern SPA (`> 40 KB` nested wrapper `<div>`s, utility classes, inline `<svg><path>` icons, and 11 interactive controls). `bytes_saved_pct` is computed against the **actual total JSON response bytes**.

| Representation | Total JSON Size (bytes) | Reduction vs Raw DOM |
|---|---:|---:|
| Raw DOM (`outerHTML`) | `69,273 B` | baseline |
| `bview map` compact region-grouped JSON (`elements` omitted by default) | `835 B` | **`-98.79%`** |
| `bview check` JSON receipt | `1,039 B` | **`-98.50%`** |

## Historical 37-case Adversarial Torture Suite (`./bview torture-check --all`)

Total end-to-end suite time: **`113,811 ms`** (**`37/37 PASS`**, `0` leftover Chrome processes):

| # | Check | Time | Result | Verified Outcome |
|---|---|---:|---|---|
| 1 | `concurrent_10_agent_isolation` | `1,181 ms` | PASS | `10/10` isolated contexts (`5 desktop` + `5 iphone15`), `0` leaks, `0` zombies |
| 2 | `planted_15_bugs_5_traps_zero_fp` | `913 ms` | PASS | `15/15` planted bugs caught (`clip=3, h_ovf=2, occ=2, ovl=2, img=1, zero=1, con=1, exc=1, http=2`), `0/5` false positives |
| 3 | `token_compression_95pct` | `403 ms` | PASS | `69,273 B` → `813 B` compact map JSON (`-98.82%`), `1,014 B` check JSON (`-98.53%`), `11` refs |
| 4 | `interactive_flow_and_mcp` | `2,055 ms` | PASS | Full `open → map → fill --ref → click --ref → wait → check` + real stdio JSON-RPC MCP round-trip |
| 5 | `killswitch_and_secret_redaction` | `472 ms` | PASS | `BVIEW_OFF=1` CLI `exit 78` + MCP `{"bypassed":true}` (`0` Chrome spawns) + 100% password/Bearer/Cookie/API-Key redacted |
| 6 | `dogfood_mobile_toolbar_clip` | `398 ms` | PASS | Caught `#btn-snip` overflow at `390×844` (`iphone15`) in `398 ms` |
| 7 | `load_stress_50_users_and_circuit_breaker` | `1,783 ms` | PASS | Remote refused; `50`-VU HTTP `17,246` reqs @ `34,492.0 req/s` (`p50=1.03ms`, `p95=1.30ms`, `p99=1.41ms`, `12.9 MB` RSS); `10`-VU browser `10/10` (`p95=462.0ms`); circuit breaker tripped on `500`s |
| 8 | `pure_blood_png_diff_and_crimson_annotate` | `1,661 ms` | PASS | Identical `0.00%`; `12px` shift `0.129%` (`1,673 px`, exact box `40,40 152×40`, `3 ms` diff); `832 px` crimson box on `diff --out` + `3,256 px` crimson callout+box on `check --annotate` |
| 9 | `zero_knowledge_1password_blind_login_and_auth_clone` | `6,315 ms` | PASS | `0644` refused; wrong-origin refused; CLI + MCP `bview_login` OK; `eval` exfil blocked; `auth-clone` to `5` workers in `10 ms` (`5/5 AUTH_OK`); `0` canary/cookie leaks |
| 10 | `live_watch_visual_regression` | `2,852 ms` | PASS | Initial `ok=true` → CSS clip edit flipped `ok=false` (`bugs=1`, `308 ms` re-check) → CSS revert flipped `ok=true`; `0` orphan Chrome processes |
| 11 | `field_regressions_8_fixes` | `4,238 ms` | PASS | `180 ms` img settle OK; input adornments `0` FP + real overlap caught; fixed auth-gate `0` OCCLUDED; multi-annotate `2` PNGs; `--help` `2ms/1ms`; `401` load `ok=true, errors=0`; TLS + MCP `bview_load` OK; fail-fast `3ms/544ms` |
| 12 | `login_show_button_and_wrong_password` | `5,578 ms` | PASS | `"Show password"` skipped (`0` clicks); wrong-password → `logged_in=false`, field cleared, screenshot masked (`12,240 px` redaction rect); valid login → `logged_in=true`, pre-login `401` auto-cleared |
| 13 | `delayed_load_settle_and_stuck_spinner` | `3,846 ms` | PASS | `1,200 ms` delayed SPA settled `ready=true` (`1,389 ms`); smart wait (`--gone-text`/`--text`/`--gone-selector`/`--url-contains`) OK; endless spinner failed `ready=false`, `STUCK_LOADING` (`1,091 ms`) |
| 14 | `empty_image_and_row_misalignment` | `448 ms` | PASS | Caught `EMPTY_IMAGE=1`, `BROKEN_IMAGE=1`, `ROW_MISALIGNMENT=1` (`#card-drift`) |
| 15 | `25_custom_checkboxes_sr_only_overlay_zero_fp_and_grouping` | `470 ms` | PASS | `0` false alarms across `25` custom checkboxes + `sr-only` + overlay buttons + offscreen items; `10` clipped rows collapsed into `1` grouped finding (`count=10`) |
| 16 | `existing_session_4_viewports_callout_annotations` | `2,829 ms` | PASS | Existing logged-in session swept across `1280x800..1920x1080` → `4` viewport results, `4` callout PNGs (`4,020 px` crimson), `4` clean PNGs (`0 px` crimson), `1` grouped finding across `4` viewports |
| 17 | `whole_site_audit_signed_in_load_and_readonly_guard` | `6,169 ms` | PASS | `bview audit` `3×2` (`6` annotated + `6` clean PNGs, baseline repeat `0` `new_bugs`); signed-in `bview load --session` `4,395` `200 OK` (`0` `401`s vs unauth `401`, `0` cookie leaks); `--read-only` blocked `"Delete Account"` & allowed `"View Profile"` |
| 18 | `lost_session_offline_and_login_status` | `2,557 ms` | PASS | Missing/closed sessions → `status="session_lost"` (`0` silent `about:blank`); offline URL → `status="network_error"` (`ERR_CONNECTION_REFUSED`, `ready=false`); `login-status` CLI + MCP `logged_in=true` (`0` leaks, `60 s` login IPC timeout) |
| 19 | `checkbox_pseudo_thumbnail_lazy_zero_fp_and_placeholder` | `893 ms` | PASS | `78` pseudo-`::after` checkboxes + `17` `6 px`-overflow thumbnails + offscreen `loading="lazy"` broken images → `0` false alarms (`status="pass"`); `--detect-placeholders` caught `1` `EMPTY_PLACEHOLDER` (`#blank-thumb-slot`, `medium`) |
| 20 | `compact_audit_unique_counts_grouped_labels_and_ok_percentiles` | `7,622 ms` | PASS | `bview audit` `2×4` compact `7,667 B` (`< 10 KB`), `0600` `raw_bugs_path`, `unique_bug_count=6` (`60` instances), `settle_capped=true`, once-per-page `page_load_ms`, `CLIP x10` non-overlapping PNG, `> 120`-char query truncated, `304` hidden; `bview load` `ok_p95_ms=0.09 ms` vs `p99_ms=121.02 ms` (`22` timeouts, `p99_capped=true`) |
| 21 | `busy_daemon_resume_and_page_by_page_persistence` | `5,114 ms` | PASS | Busy daemon returned `status="busy"` (`0` duplicates, same PID), page-by-page `/tmp/bview-runs/<id>/` persistence OK, `--resume` retried ONLY failed page 2, `--async` + `audit-status` reached `3 of 3 pages done`, `doctor --cleanup` stopped stale daemon |
| 22 | `real_chrome_timings_content_ready_and_placeholder_buttons` | `1,772 ms` | PASS | Real Chrome monotonic durations (distinct `slow_requests[]` emitted once/page), `content_ready_ms=817 ms` vs `page_load_ms=14 ms`, `repeat_slow_apis` caught `/api/s5-shared-slow` ×2 pages, `<button>` `EMPTY_PLACEHOLDER` caught, `line-clamp` + default `ellipsis` + `0.3 px` below-fold lazy image = `0` FP |
| 23 | `keepalive_ramp_up_exact_5xx_and_load_scenarios` | `389 ms` | PASS | Keep-Alive reused `4` connections for `545` reqs across 2 URLs (`histogram` + `active_req_per_sec` OK); `--ramp-ms` tripped breaker early with exact `502=5`, `503=5`, `small_sample_warning=true` |
| 24 | `codebase_discover_ui_api_and_precheck_steps` | `2,100 ms` | PASS | Discovered Vue+React+Next+FastAPI+Azure in **`0 ms`** (`< 20 ms`), resolved `/pdp/UFM-80SB`, hid `2` mutating APIs by default; `--steps` clicked `#tab-roles` & caught `#roles-clipped-btn` |
| 25 | `upgraded_map_clean_logs_margin_banner_and_ignore_writer` | `2,557 ms` | PASS | Upgraded `open` + `map` (`href`, `"Ready 0"` + aria, `header`/`sidebar`/`main`), API-only default network logs, semantic `<slug>-<vp>.png` + `28 px` top banner strip (`0` logo overlap!), `ignore --add` suppressed finding, `clean` removed runs |
| 26 | `a11y_spacing_dupe_labels_runs3_role_diff_and_html_report` | `3,697 ms` | PASS | Caught all 6 power QA detectors (`TOUCHING_CONTROLS`, `DUPLICATE_TRUNCATED_LABEL`, `LOW_CONTRAST`, `CLIPPED_FOCUS_OUTLINE`, `MISSING_A11Y_NAME`, `SMALL_TARGET`), `--runs 3` stats OK, `role-diff` proved `admin`/`readonly` boundaries, compact `<150 KB` + `--portable-html` JPEG report verified |
| 27 | `slice51_async_auth_cancel_and_urls` | `2,649 ms` | PASS | Async preserved `session_id` + joined `base_url` + relative paths + auto `mkdir -p` for `report.html`; unauthenticated redirect tripped `status="auth_lost"` (aborted at `1/3`); bad URLs → `status="invalid_url"`; `audit-cancel` cancelled in `62 ms`; `doctor` showed live daemon & Chrome PIDs |
| 28 | `slice51_discover_custom_decorators_and_tab_guard` | `1,720 ms` | PASS | `bview discover` skipped `*.test.*`/`*.spec.*`/`test_*.py` and extracted `@ui_route`/`@api_route` GET+POST in `0 ms` (`< 5 ms`); read-only guard allowed `role="tab"` `"Review & Publish"` + nav link while blocking `<button>Publish Now</button>` |
| 29 | `slice51_precision_and_a11y_focus_ring` | `519 ms` | PASS | `0` false alarms on open `role="listbox"` dropdown, uniform CSS grid (with wrapped last row), and bordered switch rows (`ov=0, un=0, tc=0`); caught live `.focus()` clipped tab focus ring (`fc=2`), button touching adjacent card (`tc=1`), and `3×` `"Untagged"` sibling cards (`dup_item=1`) |
| 30 | `slice51_compact_report_lightbox_and_load_buckets` | `4,200 ms` | PASS | Default `report.html` = `89,943 B` (`< 150 KB`, deduplicated embedded JPEGs + relative HD PNGs, lightbox `1 / N` + `←`/`→` + Clean/Annotated + `1m 54s` + `≥`), `grouped_bugs.label` populated, `settle_capped: true` → `ready: false` / `SETTLE_CAPPED`, Load 2.0 `active_req_per_sec=20.0` vs `wall_req_per_sec=7.02` + 9 extended buckets (`<=50ms`..`>10s`) |
| 31 | `slice52_t3_report_human_and_cleanup` | `3,802 ms` | PASS | MCP `html_report: true` → `<run_dir>/report.html` (`103,389 B` `< 900 KB`, embedded `data:image/jpeg;base64,` thumbnails + plain-English titles + `"Copy fix for agent"` + wrapped `.vp-tag` chips + empty-filter card hiding, `0` literal `"true"` file); `bview_login(url)` auto-opened session & logged in; `doctor --cleanup` skipped busy daemon (`skipped_busy=true`) then stopped idle `0`-session daemon (`daemon=false, chrome_procs=0`) |
| 32 | `slice52_guard_precision_untagged_and_discover` | `2,144 ms` | PASS | Expanded `--read-only` blocked `9` mutating/bulk-tab controls (including `Approve all`/`Delete all` with `role="tab"`) & allowed `"Review & Publish"` tab; `0` rounding/clearance/1px-divider FPs (`st=0, fc=0, tc=0`); caught `1280×800` standalone button-touching-card + `3×` `<button>` `"Untagged"` image tiles (`tc=1, dup=1, st=1, fc=1`); `bview discover` emitted `0` `"/GET"` and preserved all `/api` router/blueprint/decorator prefixes |
| 33 | `slice53_ref_click_invite_and_map_settle` | `3,431 ms` | PASS | `bview map` + `click --ref e4` on 5 identical-class deeply-nested rows clicked exact `"Product 3"` (NEVER row 1!); signed-in async audit containing `/invite` marked `/invite` as `redirected` and completed `3/3` pages without aborting as `auth_lost`; `bview map --settle-ms` waited `613 ms` for `600 ms` spinner (`ready: true`, button present) and honestly reported `ready: false, settle_capped: true` when capped |
| 34 | `slice53_sharp_budget_lightbox_discover_and_untagged` | `11,907 ms` | PASS | 16-page × 4-viewport MCP `bview_audit` with `html_report: true` (NO explicit `annotate`) auto-captured `64` PNG pairs and embedded crisp WebPs in **`273,537 B`** (`< 850 KB`) with lightbox zoom (`Fit`/`100%`/`150%`/`200%`/`300%`/`−`/`+`); Azure Functions `host.json` + `@ui_route("ui/budget")` emitted `/api/ui/budget` & rejected `/products/$:sku` template interpolations; 10 stacked `<li>` rows with parent 1px border gave `0` `TOUCHING_CONTROLS` while `3×` nested `<span class="badge">Untagged</span>` cards were caught as `DUPLICATE_ITEM_LABEL` |
| 35 | `slice54_webp_all_pages_zoom_and_redirect` | `8,244 ms` | PASS | 17-page × 2-viewport MCP `bview_audit` embedded valid `data:image/webp;base64,` for **ALL `17/17` pages** (including page 17 `/products/97000050758` at `9,311 B`) in **`263,190 B`** (`< 900 KB`, `0` JPEGs); live Chrome lightbox `300%` zoom enlarged `#lb-img` from `1312 px → 3840 px` (`flex-shrink: 0`, `scrollOk=true`); redirected `/` → `/overview` matched exact issue counts across summary table & detail card (`tableCount=3`, `cardMetaCount=3`, `cardRows=3`, `cardNoIssues=false`) |
| 36 | `slice54_below_fold_untagged_category_and_before_bg` | `342 ms` | PASS | Caught below-fold `3× "Untagged"` thumbnail cards at `y >= 1800 px` on both `1280×800` & `1440×900` (`u1280=true`, `u1440=true`, `belowFold=true`); `3` sibling cards with distinct `<h3>` titles (`bssh`/`bmerge`/`broute`) sharing a `"Remote & Fleet"` category badge gave `0` `DUPLICATE_ITEM_LABEL` false alarms (`catFP=false`); `<mark>` with `::before { background: #E51732; z-index: -1 }` gave `0` `LOW_CONTRAST` false alarms (`lowContrast=0`) |
| 37 | `w2c_recovery_hints_and_visual_baseline` | `6,338 ms` | PASS | Stale-ref click, sign-in redirect, covered element and timeout return recovery JSON with live `suggested_refs` (CLI + MCP); clean baseline = `0` images (`410 B` check, `501 B` audit); colour, move and text changes = exact box + one WebP (`1,384–1,760 B`); full-page noise stays `42,216 B` (`<= 60 KB`) |

## Reproduce Locally

```sh
blood build --release -o ./bview
./bview torture-check --all
```
