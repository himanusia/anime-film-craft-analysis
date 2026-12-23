---
name: anime-film-craft-analysis
description: Run deep, evidence-grounded film-craft video analysis of anime, films, or multi-episode series using two-level video inspection (1 FPS + audio macro pass and 12 FPS key-scene micro pass), structured shot/beat/ASL logging, deterministic arithmetic and style linting, multi-episode holistic synthesis, and stateless Blind Judge QA loops. Use whenever the user asks to analyze anime or video cinematography, directing, editing rhythm, ASL, sakuga, frame-by-frame animation, multi-episode series craft, or studio-to-studio film-craft comparisons.
---
# anime-film-craft-analysis

A reproducible, evidence-grounded workflow for auditing film craft across single episodes, full seasons, or cross-series comparisons using direct video inspection, structured quantitative logs, deterministic verification gates, and stateless Blind Judge QA.

## When to Use

- Analyzing directing, cinematography, framing, editing rhythm, animation/sakuga, production design, or sound design of anime or video episodes directly from official streams or local video files.
- Producing quantitative shot/beat/ASL metrics (`shots.json`), micro-motion breakdowns (`key_scenes_24fps.md`), and structured cinema-craft essays (`analysis.md`).
- Synthesizing multi-episode seasons, studio transitions, or cross-franchise comparisons backed by verified episode logs.
- Running reproducible, score-gated Blind Judge QA loops on episode or holistic synthesis reports.

## Core Principles

- **Direct Visual Grounding Only:** Every timestamp, shot count, frame count, and visual claim must come from actual video inspection (never from episode summaries, wikis, or memory backfill).
- **Two-Level Inspection Protocol:** Separate macro narrative/rhythm measurement (`1 FPS + audio`) from micro animation/compositing inspection (`12 FPS` on selected key windows) so long runtimes stay accurate without losing sakuga detail.
- **Deterministic Math and Style Gates:** Always compute sums, weighted ASLs, ratios, medians, SDs, and style-lint checks via Python scripts (`ROUND_HALF_UP`) before running any Blind Judge audit.
- **Methodological Transparency:** Explicitly state sampling limits (`1 Hz` lower-bound cut / upper-bound ASL, `native_24fps_verified: false` when sampled at `12 FPS`), missing catalog episodes, duration normalization (e.g., longer OVAs), and rubric sensitivity.

## Workflow Steps

### 1. Catalog Discovery and Persistent State Setup

1. Verify every target video URL or local path and record its exact runtime in seconds inside a persistent `state/manifest.json` file (one track per episode plus holistic synthesis tracks).
2. Flag any missing or region-locked episodes upfront in `manifest.json` so downstream totals never fabricate absent data.
3. Organize deliverables cleanly on disk:

```
<project-root>/
├── state/
│   ├── manifest.json
│   └── rubric.md
├── <series>/<season>/epXX/
│   ├── shots.json
│   ├── key_scenes_24fps.md
│   └── analysis.md
└── synthesis/
    ├── <series>_synthesis.md
    └── master_comparison.md
```

### 2. Level 1 Macro Inspection (`1 FPS + Audio`)

1. Inspect the full episode at `1 FPS` with audio (using `google:load_video` in sequential chunks or local frame/audio extraction).
2. Log inclusive 1-second intervals (`total_1s_segments`), operational narrative/comedy beats (`beats`), and estimated cut counts (`est_cuts`) in `shots.json`.
3. Define a `beat` operationally as one cohesive narrative or comedy unit bounded by a location shift, tonal pivot, or complete setup-punchline cycle (counting OP, ED, and eyecatch wrappers separately when present).
4. Compute weighted ASL as `total_1s_segments / total_est_cuts` (`ROUND_HALF_UP`). Note explicitly that `1 Hz` sampling makes `est_cuts` a lower bound and `ASL` an upper bound because sub-second flash cuts can compress into one interval.

### 3. Level 3 Micro Inspection (`12 FPS` Key Windows)

1. Select 4 representative key scenes per episode (covering early, mid, action/comedy peak, and climax) with uniform 6-second windows (`6s x 12 FPS = 72` frame samples per window, `288` samples per episode).
2. Inspect exact frame-by-frame motion, `on-twos` vs `on-ones` cadence, smears, chromatic aberration, whiteout impact bursts, camera orbits, rack focus, and compositing layers.
3. Record exact window start/end timestamps, sample counts (always bounded `<= 72` per 6s window), and `native_24fps_verified: false` in `key_scenes_24fps.md`.

### 4. Structured Episode Analysis (`analysis.md`)

1. Write the episode report anchored to verified timestamps from `shots.json` and `key_scenes_24fps.md`, covering:

- Narrative structure, pacing, and beat/cut density
- Cinematography, shot-scale economy, framing, and camera movement
- Animation mechanics, character acting, and sakuga breakdown
- Editing rhythm, comedic/dramatic timing, and audio-visual sync
- Production design, color script, lighting, and compositing
- Sound design, music cues, silence drops, and vocal performance
- Tonal cohesion, thematic resonance, and overall direction

2. Score each episode on a consistent 8-dimension `/10` rubric with equal weights, verifying that the displayed overall score equals the exact arithmetic mean (`ROUND_HALF_UP`) of its 8 dimensions.

### 5. Holistic Synthesis and Cross-Series Comparison

1. Aggregate all verified episode logs programmatically in Python (never by manual addition) to produce season, era/studio, and grand-total tables.
2. When comparing asymmetric corpora (e.g., 1-cour vs multi-season franchise), include an apples-to-apples 1-cour baseline alongside full-corpus totals.
3. Normalize non-standard runtimes (such as extended OVAs) to the standard TV runtime when comparing `Cut/Ep`.
4. Verify key department-head staff credits (director, series composition, character design/CAD, editor, color designer, DoP, art director, composer, sound director) symmetrically across compared works using primary databases, noting any unverified sub-season credits transparently.
5. Report dispersion metrics (median, SD, min-max range) and sensitivity checks (e.g., pure 8-dimension sub-sample vs mixed templates, wrapper-beat sensitivity).

### 6. Deterministic Lint Gate and Blind Judge QA Loop

1. Run a Python verification gate before every audit wave:

- Confirm every table sum, weighted ASL, ratio, percentage, and sample total reconciles under `ROUND_HALF_UP`.
- Confirm zero forbidden punctuation or style violations (zero em-dashes, en-dashes, spaced hyphens, semicolons, or stray typos when clean prose hygiene is required).

2. Freeze an immutable snapshot copy (e.g., `state/audit_snap_<track>_wN/`) and launch `N >= 2` identical, stateless Blind Judges per track via `invoke_subagent`.
3. Enforce strict blindness: never reveal target scores, loop numbers, prior fixes, or peer judge outputs to Blind Judges.
4. Require every judge to return an overall score `/10`, explicit `P0 / P1 / P2` counts, and line-cited concrete fixes.
5. Iterate until the Dual Termination Gate passes: minimum required loops completed, every judge scores `>= 8.5/10`, and **`0 P0, 0 P1`** across the panel.
6. Sync verified files, commit to git, and post aligned progress updates (e.g., monospace `<pre>` tables in Telegram when configured).

## Gotchas

- **Never estimate or extrapolate missing episodes:** Disclose absent catalog episodes explicitly and note directional bias if the missing episodes belong to a smaller sub-group.
- **Avoid regex-blind table parsing:** Episode reports can use varied numbering or decimal separators (`.` vs `,`). Normalize decimal commas and map dimensions semantically when aggregating per-dimension scores.
- **Distinguish raw vs rounded percentages:** When a percentage difference computed from unrounded values differs by `0.1%` from rounded table values, state both explicitly so independent auditors never flag a phantom discrepancy.
- **Keep Level 3 sample counts physically bounded:** A 6-second window at `12 FPS` holds at most `72` sampled frames; verify every cited sub-action sum fits inside its window.
- **Separate macro Level 1 timestamps from micro Level 3 windows:** Explicitly label whether a cited timestamp comes from the `1 FPS` macro log or a `12 FPS` key-scene window.
