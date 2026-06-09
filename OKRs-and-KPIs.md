# OKRs and KPIs
**Project:** WorldScan — Training Data Platform for Robot Foundation Models
**Last updated:** June 9, 2026

## Objectives and Key Results (OKRs)

| Objectives and Key Results (OKRs) | Scores and Notes |
|---|---|
| **O1: Prove a phone scan can be turned into a usable simulation environment for a single, well-defined robot task.** | **0.7 — Delivered.** End-to-end product live: video → reconstruction → validation → MJCF build → trained policy running a task, all in one stack. |
| KR1: Ship a working pipeline that converts a phone scan of one room type into a loadable environment in one simulator (MuJoCo or Isaac Sim — pick one). | **0.7 — Delivered.** MuJoCo selected; `rl_env` builds a loadable MJCF from a mesh. Scope expanded beyond one room type — input is now a phone *video* walkthrough, with swappable reconstruction backends (VGGT, Pi3, MapAnything, depth-fusion). |
| KR2: Successfully process $\geq 3$ scans end-to-end through the pipeline with no manual cleanup. | **0.5 — On track.** "No manual cleanup" infra in place: automated 6-check mesh validation + auto-fallbacks (hull fallback, boundary walls for partial scans). *Confirm/update with real count of clean end-to-end scans run.* |
| KR3: Demonstrate one robot policy (scripted or RL) executing one task in a WorldScan-generated environment. | **0.7 — Delivered.** Navigation task (`NavEnv`) running both a greedy baseline and a trained PPO policy; ~9/10 success on the sample room. |
| **O2: Validate that robotics researchers see real value in this kind of data.** | **0.5 — On track.** *Update with current discovery status.* |
| KR1: Get $\geq 1$ external researcher to load and try a WorldScan-generated environment. | **0.3 — TBD.** Product is now in a loadable state for an external user to try. *Fill in once a researcher has run it.* |

## Key Performance Indicators (KPIs)

| KPI | Details | Relevant Metrics and Notes |
|---|---|---|
| **Pipeline success rate** | % of submitted scans that convert to a loadable environment without manual intervention. | Now instrumentable via the validation report. *Drop in current rate.* |
| **Pipeline conversion time** | Wall-clock time from scan upload to loadable environment. | Reconstruction + build run as tracked Inngest jobs; per-step timing is visible. *Drop in p50.* |
| **# of environments generated** | Cumulative count of environments successfully produced. | Each project persists its build artifacts (`scene.xml` + meshes). *Drop in cumulative count.* |
| **# of customer discovery conversations** | Distinct researchers or practitioners we've had a substantive conversation with. | *Drop in count + who/what learned.* |

## Score Key
$0$ — Not Started · $0.3$ — To Be Determined · $0.5$ — On Track · $0.7$ — Delivered · $1.0$ — Beyond Expectations