---
updated: 2026-11-08
tags: [plan, coding-pod, ed-coding, decoupling, shadow-eval]
---
# Decoupled ED Coding — shadow variance test plan (11/07 UTC)

Jira `RCM-55`, eval plan check 2 (online agreement). Same design as the clinic online eval's same-night
noise-floor test (Notion "Decoupled Clinic Coding Online Evals — Prod Shadow, Nights 1–3"). Repo plan:
`coding-ai-harness/ed/experiments/decoupled-ed-shadow-eval/plan.md`.

## Goal

On live Mercy prod traffic, is the Decoupled shadow (`rcm-ed-coding`) another draw of legacy ED Coding?
Shadow-vs-legacy disagreement must stay within legacy's own same-day run-to-run noise.

## Why a re-run is needed

In prod each encounter is coded once by legacy and once by the shadow, so prod alone gives **X** (shadow vs legacy)
but not **W** (legacy vs itself). W comes from re-running legacy twice in the harness on a sample of the same
encounters, with prod's inputs, build and config.

```
11/07 UTC paired encounters (≈7,874, legacy run after 00:31 UTC)
  └─ random 1,000 (seed 7)
       ├─ X: prod shadow vs prod legacy                 ← already in prod Postgres
       └─ prod inputs (silver row, same HAR + batch_id)
            └─ legacy in harness ×2 at prod's build    → W: legacy vs itself
                 → pass: X ≤ upper(W) and paired X − W CI contains 0, every axis + coverage
```

## Why 11/07 UTC

| 11/07 UTC | encounters | succeeded | failed |
|---|---|---|---|
| legacy | 7,898 | 7,892 | 6 |
| shadow | 7,884 | 7,882 | 2 |
| paired (both succeeded, same day) | 7,874 | | |

- The only complete, clean shadow day: shadow started 11/06 18:33 CT, and from 11/08 00:50 UTC both paths fail
  (prod Anthropic key returns 401 — see Notion "ED Coding prod outage — Anthropic API key rejected (11/08)").
- 11/07 Central loses its last ~5 h to the outage (441 impacted), so UTC is cleaner.
- Prod moved to `hotfix/deploy` @ `37d9048936` between 00:08 and 00:30 UTC on 11/07 → keep only pairs whose legacy
  run is after 00:31 UTC.

## Steps

| # | step | detail |
|---|---|---|
| 0 | Re-score step A on 11/07 UTC | `score_shadow.py --tz UTC` (to add); failed legacy runs excluded; same population as step B |
| 1 | Sample | simple random 1,000 of the 11/07 UTC pairs, numpy seed 7 |
| 2 | Inputs | `mercy_standard.ed_coding.silver_ed_coding` row with the same `hsp_account_id` + the legacy run's `batch_id`. Prod input is already provider-notes-only (9,443 / 9,443 rows on 11/07 have one note, `ED Provider Notes`) → no ablation |
| 3 | Dataset | `ed/dataset/shadow-prod-20261107-1k/` via `ed.build_dataset`; validate; `scripts/sync_data.sh push` (PHI → GCS) |
| 4 | Build | qh-platform worktree at `37d9048936` (`hotfix/deploy`) = prod image `42314689272-7259-1` |
| 5 | Re-run legacy | harness `--profile ed` ×2 (seeds 101, 102), fresh LLM calls, `--note-path prod-gcs`, `abstention_policy=claude_gpt`, `facility_scoring_enabled=false`, GPT-5.4; GPT-vote redo until 0 missing; no writeback |
| 6 | Score | see below |
| 7 | Report | `reports/` in the experiment folder; Notion only when asked |

## Scoring

- **Axes:** PRO (`ai_professional_code_original`, base code), MDM, COPA / DATA / RISK (`*_level_original`),
  critical care (99291), gate decision (`abstention.pro_verdict`), coverage.
- **W** = harness legacy run 1 vs run 2. **X** = prod shadow vs prod legacy, same 1,000.
- **Pass (pre-registered, as clinic):** every axis and coverage: X ≤ upper(W) and paired X − W 95% CI contains 0
  (or upper bound ≤ 0). Bootstrap over encounters, 10,000 resamples, seed 7.
- **Also report:** Y = harness legacy vs prod legacy (should ≈ W; clinic saw Y higher); coverage paired Δ + McNemar
  on one-sided holds; direction of disagreement (share up, net shift).

## Sample size

- Clinic used **300** per night (CIs ≈ ±3 pp). ED uses **1,000**: CIs ≈ ±1.5–2 pp, same n as the offline 1K, and
  ED has ~7,900 pairs/day vs clinic's 1,667.

## Not covered

- Decoupled's own run-to-run variance (one shadow run per encounter). Measured offline (Offline Evals 1.3
  variance: Decoupled ×3 vs Current ×3, PASS 7/7).

## Context: step A so far (11/07 Central, all pairs, n = 7,910)

| axis | X: shadow vs legacy | offline W (legacy vs legacy, 1K) |
|---|---|---|
| PRO | 5.5 [5.0, 6.0] | 6.6 [5.4, 7.9] |
| MDM | 5.5 | 6.5 [5.3, 7.8] |
| COPA | 6.3 | 7.1 [5.9, 8.5] |
| DATA | 5.9 | 5.5 [4.4, 6.7] |
| RISK | 5.5 | 4.9 [3.9, 6.1] |
| critical care | 0.1 | 0.1 [0.0, 0.2] |
| gate | 9.7 [9.1, 10.4] | 10.5 [9.0, 11.9] |

Coverage 87.2 vs 87.2, Δ −0.1 [−0.8, +0.6]; McNemar p = 0.89. Direction: share up 49%, net −0.2 [−0.7, +0.4].

## Timing

Steps 0–4 ≈ 30 min; step 5 ≈ 2 h (two harness runs in parallel). Harness uses our own Anthropic key — unaffected
by the prod key outage.
