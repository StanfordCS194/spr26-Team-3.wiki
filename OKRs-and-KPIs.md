# OKRs and KPIs

**Project:** WorldScan — Training Data Platform for Robot Foundation Models
**Last updated:** May 5, 2026

## Objectives and Key Results (OKRs)

| Objectives and Key Results (OKRs) | Scores and Notes |
|---|---|
| **O1: Prove a phone scan can be turned into a usable simulation environment for a single, well-defined robot task.** | 0.3 — Scope and target room type defined; pipeline architecture in progress |
| KR1: Ship a working pipeline that converts a phone scan of one room type (e.g., a desk/office setup) into a loadable environment in one simulator (MuJoCo or Isaac Sim — pick one). | 0.5 — On track; simulator selected, initial pipeline components working |
| KR2: Successfully process $\geq 3$ scans end-to-end through the pipeline with no manual cleanup. | 0.3 — TBD; depends on KR1 stabilizing |
| KR3: Demonstrate one robot policy (scripted or RL) executing one task in a WorldScan-generated environment. | 0 — Not Started |
| **O2: Validate that robotics researchers see real value in this kind of data.** | 0.5 — On track; customer discovery underway |
| KR1: Conduct $\geq 8$ customer discovery interviews with robotics researchers or sim-to-real practitioners. | 0.5 — On track; initial interviews completed, pipeline of contacts built |
| KR2: Get $\geq 1$ external researcher to load and try a WorldScan-generated environment. | 0.3 — TBD; pending KR1 readiness |

## Key Performance Indicators (KPIs)

| KPI | Details | Relevant Metrics and Notes |
|---|---|---|
| **Pipeline success rate** | % of submitted scans that convert to a loadable environment without manual intervention. | Leading reliability signal. Track on every scan we run. |
| **Pipeline conversion time** | Wall-clock time from scan upload to loadable environment. | Leading signal for pipeline maturity. Track p50; we're not optimizing it yet, just measuring. |
| **# of environments generated** | Cumulative count of environments successfully produced. | Direct volume signal toward O1.KR2. |
| **# of customer discovery conversations** | Distinct researchers or practitioners we've had a substantive conversation with. | Leading signal toward O2. Quality matters more than count — note who and what we learned. |

## Score Key

$0$ — Not Started · $0.3$ — To Be Determined · $0.5$ — On Track · $0.7$ — Delivered · $1.0$ — Beyond Expectations