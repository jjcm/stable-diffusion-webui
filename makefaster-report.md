# makefaster autoresearch report — jjcm/stable-diffusion-webui

A [makefaster.dev](https://makefaster.dev) autoresearch loop was run against the served Gradio
web UI of this fork (entry URL: the main txt2img UI at `/`). This file is the session record;
**no optimization met the keep bar, so no functional changes are included** — every experiment
was reverted per the loop's discipline.

## Method

- Served UI: `python launch.py --ui-debug-mode` (real txt2img UI, no model load, CPU-only VM),
  measured at `http://127.0.0.1:7860/`.
- Tooling: Lighthouse 12.8.2, `--preset=desktop`, headless Chrome, median of 5 runs per condition.
  TTI is Lighthouse's real `interactive` audit.
- Cold = fresh profile + storage reset. Warm = persistent profile after a priming visit
  (`--disable-storage-reset`).
- North star: LCP. Keep rule: LCP must improve past the measured noise floor (50 ms) AND by
  ≥5% or ≥20 ms, whichever is larger (≈93 ms cold, ≈37 ms warm).

## Baseline / final

| mode | LCP | TTI | FCP | TBT | bytes | perf score |
|------|-----|-----|-----|-----|-------|------------|
| cold (baseline) | 1850 ms | 1850 ms | 641 ms | 173 ms | 615 KB | 87 |
| warm (baseline) | 749 ms | 749 ms | 286 ms | 170 ms | 164 KB | 95 |
| cold (final, all reverted) | 1834 ms | 1834 ms | 637 ms | 174 ms | 615 KB | 87 |
| warm (final, all reverted) | 749 ms | 749 ms | 286 ms | 174 ms | 164 KB | 95 |

## Iterations (all reverted)

| # | hypothesis | cold LCP Δ | notes |
|---|-----------|-----------|-------|
| 1 | Skip per-mutation MutationObserver work during initial UI mount | +9 ms | within noise; observer work is not on the simulated critical path |
| 2 | `defer` the ~30 injected classic `<script>` tags | −7 ms | cold FCP improved 641→445 ms (−31%) but the north star didn't move; FCP-only win |
| 3 | Brotli compression (brotli-asgi, gzip fallback) | −37 ms (−2.0%) | warm −45 ms (−6.0%), cold bytes 615→547 KB; real but below the ≥93 ms keep bar |
| 4 | Preload gradio boot chain (`/info`, `theme.css`, modulepreload Blocks/Button) | −18 ms | no double-fetches, but warm regressed +29 ms from early contention |
| 5 | Preload theme woff2 fonts to avoid post-mount font-swap repaint | +31 ms | font bytes contend with critical resources; warm flat |

Stopped after 5 consecutive misses (`stoppedReason: "miss-streak"`).

## Why LCP wouldn't move

93% of cold LCP is render delay dominated by main-thread evaluation of the Gradio bundle
itself (`index-*.js` ~397 ms + `Blocks-*.js` ~318 ms of scripting): the entire multi-tab UI
(~2000 components) mounts client-side before the first meaningful paint. The levers available
in this repo (script loading, compression, preloads, observer work) sit outside that critical
path. Moving the north star would require reducing the number of components Gradio mounts at
startup (e.g. lazy-building non-default tabs) or upgrading/rebuilding the Gradio frontend —
both out of scope for one-hypothesis iterations.

Iterations 2 (defer scripts, −31% FCP) and 3 (Brotli, −11% cold bytes, −6% warm LCP) are
honest secondary-metric wins worth considering outside this loop's strict LCP contract.
