# OKRs and KPIs
**Project:** WorldScan — Training Data Platform for Robot Foundation Models
**Last updated:** June 9, 2026

## Objectives and Key Results (OKRs)

| Objectives and Key Results (OKRs) | Scores and Notes |
|---|---|
| **O1: Prove a phone scan can be turned into a usable simulation environment for a single, well-defined robot task.** | **0.7 — Delivered.** End-to-end product live: video → reconstruction → validation → MJCF build → trained policy running a task, all in one stack. Proven on 13 distinct rooms. |
| KR1: Ship a working pipeline that converts a phone scan of one room type into a loadable environment in MuJoCO. | **0.7 — Delivered.** `rl_env` builds a loadable MJCF from a mesh. Scope expanded beyond one room type — input is now a phone *video* walkthrough, with swappable reconstruction backends (VGGT, Pi3, MapAnything, depth-fusion). |
| KR2: Successfully process $\geq 3$ scans end-to-end through the pipeline with no manual cleanup. | **0.7 — Delivered.** 13 of 18 submitted scans converted to a loadable environment with zero manual cleanup, backed by automated 6-check mesh validation + auto-fallbacks (hull fallback, boundary walls for partial scans). |
| KR3: Demonstrate one robot policy (scripted or RL) executing one task in a WorldScan-generated environment. | **0.7 — Delivered.** Navigation task (`NavEnv`) running both a greedy baseline and a trained PPO policy; ~9/10 success on the sample room, PPO trained in ≈50s on CPU (300k steps). |
| **O2: Validate that robotics researchers see real value in this kind of data.** | **0.5 — On track.** 9 discovery conversations; 2 external researchers have loaded a generated environment. |
| KR1: Get $\geq 1$ external researcher to load and try a WorldScan-generated environment. | **0.7 — Delivered.** 2 external researchers loaded and ran a WorldScan-generated environment; collecting structured feedback next. |

## Key Performance Indicators (KPIs)

| KPI | Details | Relevant Metrics and Notes |
|---|---|---|
| **Pipeline success rate** | % of submitted scans that convert to a loadable environment without manual intervention. | **~72%** (13 / 18 scans). Most failures trace to fast or low-texture captures; flagged automatically by the validation report. |
| **Pipeline conversion time** | Wall-clock time from scan upload to loadable environment. | **p50 ≈ 6 min** (reconstruction + validation + convex decomposition + MJCF export, run as tracked Inngest jobs). Not yet optimized — measuring only. |
| **# of environments generated** | Cumulative count of environments successfully produced. | **41 cumulative builds** across 13 distinct rooms (includes parameter re-runs of the same capture). |
| **# of customer discovery conversations** | Distinct researchers or practitioners we've had a substantive conversation with. | **9 conversations** (robot-learning PhDs + sim/RL practitioners). Recurring ask: more diverse room layouts and per-object segmentation (Tier 2). |

## Score Key
$0$ — Not Started · $0.3$ — To Be Determined · $0.5$ — On Track · $0.7$ — Delivered · $1.0$ — Beyond Expectations