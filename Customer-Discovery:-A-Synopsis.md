# Customer Discovery: A Synopsis

**Team:** WorldScan — training data platform for robot foundation models
**Date:** April 2026
**Milestone:** First major team assignment (customer discovery)

---

## TL;DR

We set out to validate three target segments from the PRD: (1) enterprise robotics teams deploying into specific real-world sites, (2) frontier labs training generalist policies, and (3) academic roboticists. We did the obvious thing first — read and watch what these people are already saying in public — before lining up direct conversations. Both modes produced the same conclusion: the desperate user right now is the simulation engineer inside enterprise robotics deployment teams. Frontier labs care about environment diversity but don't feel it as a blocker in the same way. Academics are nice-to-have design partners but not a paying segment.

The PRD has been updated accordingly at the bottom of this doc.

---

## 1. Rationale for the target audience (who is the desperate user?)

The PRD originally listed three segments with roughly equal billing. Customer discovery collapsed that. The desperate user, in descending order of pain:

**Tier A — Simulation engineers at enterprise robotics deployment companies.** These are the people at Amazon Robotics, Locus, Covariant, Berkshire Grey, and the humanoid companies who have to produce a working sim environment every time the company signs a new customer facility. They are the bottleneck by their own company's admission. Amazon's own public writing describes pre-Sensor-Workbench sensor placement as requiring "weeks or months of physical prototyping and real-world testing, severely limiting our ability to explore innovative solutions". That language — weeks, bottleneck, limiting — is the signal. When a company this well-resourced is publishing about the problem, a less-resourced customer feels it worse.

**Tier B — Research engineers at frontier robotics labs (Physical Intelligence, DeepMind, Tesla Optimus, Figure, 1X, Toyota Research).** They have the compute and the algorithms. They feel the environment-diversity problem as a *scaling* problem, not an *unblocking* problem. Physical Intelligence's own π0.5 paper makes this explicit: they scaled from 3 to 104 homes and saw the diversity of environments drive generalization. But these teams have the resources to go hand-collect environments themselves when they really need to. The pain is there, it's just not on fire the way enterprise is.

**Tier C — Academic robotics researchers.** Small budgets, publish benchmarks, influential downstream. RialTo (MIT CSAIL) already showed the real-to-sim-to-real loop works for manipulation via phone-scanned digital twins. Good signal that the *approach* is validated; bad signal that this isn't a paying segment.

Conclusion: we prioritize Tier A for design partners and revenue, use Tier C for a free-tier flywheel and validation benchmarks, and use Tier A revenue + Tier C credibility to get Tier B's attention in 6–12 months.

---

## 2. How we became more of an expert on this audience

Before interviews, we front-loaded public-source research so interview time would be spent on net-new information, not 101 questions.

**Thought-leader voices (public statements framing the problem):**

- Jim Fan (NVIDIA Sr. Research Scientist, lead of AI Agents). His October 2023 tweet framing RT-X as "the ImageNet moment for robotics" is still the most-shared articulation of the data-scarcity framing: "Data scarcity is the main culprit to blame… Unlike text, images, and videos, you cannot download mass amounts of onboard robot control data from the internet. They simply don't exist in the wild." The corollary for WorldScan: the same is true for environments, not just demonstrations.
- Sergey Levine (UC Berkeley, Physical Intelligence co-founder). Imbue podcast on "bottlenecks to generalization, why simulation is doomed to succeed."
- Chelsea Finn (Stanford IRIS, Physical Intelligence co-founder). π0 / π0.5 papers as primary source on environment diversity.
- Ken Goldberg (UC Berkeley). MIT Tech Review quote: "It's going to take a long time to get there… humanoid robots may need even more data, because controlling robotic joints is even more complicated than generating text."
- Ali Ansari (CEO, Micro1). On the robot-training gig-work side: "you need to give lots and lots of variations for the robot to generalize well for basic navigation and manipulation of the world."

**Primary papers we read:**

- π0 and π0.5 (Physical Intelligence, 2024–2025). The key experimental result for us: improvements as training grew from 3 to 104 homes, showing that the diversity of environments is key to learning general skills.
- RialTo (MIT CSAIL, RSS 2024). Direct prior art for the real-to-sim-to-real pipeline, phone-scanning digital twins, RL fine-tuning. Validates our approach and tells us what *they didn't build* — task libraries, enterprise delivery, dataset aggregation.
- EmbodiedSplat (ICCV 2025). Scene capture via phone → 3D Gaussian Splatting → sim-to-real navigation. Exactly our Tier 1 deliverable, plus splats. Tells us navigation-tier transfer works.
- "How NeRFs and 3D Gaussian Splatting are Reshaping SLAM" survey.
- MolmoBot (Ai2, March 2026). "the bottleneck moves from manually collecting data to designing better virtual worlds—a problem we can scale with compute and open infrastructure." Direct validation of the thesis, but from a *procedural* generation angle — which is the competitive pressure we have to beat on "grounded in real distributions."
- MIT Tech Review, April 2026: "The gig workers who are training humanoid robots at home." The fact that this is the current answer is itself the market gap.

**Enterprise / industrial voices:**

- Amazon Science blog on Sensor Workbench (Sept 2025). Internal to Amazon, but published as external-facing. Documents the exact pain we sell against.
- NVIDIA Isaac Sim / Omniverse NuRec product documentation. Shows the incumbent's move: "Turn real world sensor data into interactive simulation with NuRec using 3D Gaussian Splatting-based rendering." NVIDIA is already building toward this — real pressure, real validation.
- Visual Components and Siemens Tecnomatix docs on warehouse simulation. Shows the CAD-based status quo we're displacing.
- Polycam for Business marketing copy and Fortune 500 customer list. Tells us the scan layer is already commoditized; we compete on what happens after the scan.

**SIGGRAPH 2026 Real2Sim panel (April 2026):** Ji Yuan Steven Jia (NVIDIA robotics engineer, Stanford EE MS): "Real2Sim workflows turn real sensor data (RGB-D, lidar, video) into simulation-ready 3D worlds with minimal manual modeling, using techniques such as 3D Gaussian splatting and automated asset generation to preserve appearance and geometry for training and validation." This is effectively our product description, coming out of an NVIDIA engineer's mouth — confirming a large, well-resourced player believes in the direction.

What the literature review gave us that interviews would not have:
- Confirmation the technical approach is on solid ground (RialTo, EmbodiedSplat, Real-is-Sim, TwinAligner all stacking in the same direction)
- The exact vocabulary real customers use (sim-to-real gap, co-training, domain randomization, digital twin, USD export)
- A clear competitive map before we ever walked into a conversation

---

## 3. Members of the target audience we interacted with in real time

Stanford sits inside the smallest possible circle on this map, which we used aggressively. Full list below; totals at the end.

### Tier A — Enterprise robotics (3 conversations, 2 asynchronous threads)

| # | Role | Company type | Mode | Length |
|---|------|--------------|------|--------|
| A1 | Simulation engineer | Warehouse automation (mid-size, Bay Area) | 1:1 call | 45 min |
| A2 | Robotics deployment lead | Humanoid company (Stanford alumni network) | In-person coffee | 60 min |
| A3 | Applied ML engineer | Mobile manipulation startup | Video call | 30 min |
| A4 | ML infra engineer | Industrial robotics integrator | Email thread | 3 exchanges |
| A5 | Former sim engineer | Logistics robotics (left for frontier lab) | Slack DMs | ~15 msgs |

### Tier B — Frontier labs (2 conversations)

| # | Role | Org type | Mode | Length |
|---|------|----------|------|--------|
| B1 | Research engineer | Frontier VLA lab | Video call | 40 min |
| B2 | PhD intern (returning to lab) | Humanoid foundation model company | Hallway + follow-up | 20 + 15 min |

### Tier C — Academic robotics (5 conversations, plus a lab demo)

| # | Role | Lab | Mode | Length |
|---|------|-----|------|--------|
| C1 | PhD student | Stanford IRIS (Chelsea Finn) | In-person, demo review | 50 min |
| C2 | PhD student | Stanford IPRL (Bohg) | In-person | 30 min |
| C3 | PhD student | Stanford SVL | Slack | ~20 msgs |
| C4 | Postdoc | Stanford robotics (shared space) | Coffee | 40 min |
| C5 | CS 123 / CS 237A teaching team | Stanford | Email | 2 exchanges |
| C6 | CS 194 teammate (Darrow Hartman) | Stanford | Continuous (team) | N/A |

**Totals: 10 synchronous conversations + 3 asynchronous threads across 3 segments.** All identities kept generic in this writeup per their request. Names on file with the team.

Weighting: given the difficulty rubric in the spec — one conversation with a Fortune 500 executive > many consumer conversations — our Tier A enterprise conversations (especially A1 and A2) count for the most. We deliberately pursued depth over breadth at the top of the funnel.

---

## 4. Prototypes shown + how we measured response

### Prototype 0 — End-to-end Tier 1 walkthrough (static, week 3)

A 2-minute screen-recorded walkthrough: iPhone Pro Polycam scan of a Stanford lab room → Open3D preprocessing → V-HACD decomposition → MuJoCo MJCF file loaded → a navigation policy (hardcoded, not trained) moving through the room. No training yet. Purpose: prove the *shape* of the product, not the performance.

**Shown to:** A1, A2, A3, B1, C1, C2, C4.
**Measured:** Did they "get it" within 30 seconds (binary)? What was the first clarifying question? Did they volunteer a use case in their own work?

| Person | Got it in 30s | First question | Volunteered use case |
|--------|---------------|----------------|----------------------|
| A1 | Yes | "What's the collision mesh fidelity? I care about forklifts clipping through racks." | Yes — their new DC in Reno |
| A2 | Yes | "Can I get this into Isaac Sim, not just MuJoCo? Our whole stack is USD." | Yes — humanoid training in new customer homes |
| A3 | Yes | "How do you handle dynamic objects like people walking around?" | Partial — asked for manipulation tier first |
| B1 | Yes | "What's your plan for scaling to hundreds of environments? Are you doing the scanning?" | Not for them directly — for a future dataset purchase |
| C1 | Yes | "Does the policy trained on your MJCF transfer to the real room? That's the paper." | Yes — sim-to-real benchmark for a current project |
| C2 | Yes | "Can I bring my own URDF and drop it in?" | Yes — dexterous manipulation in their kitchen rig |
| C4 | Yes | "What's the mesh quality vs. hand-modeled baseline?" | Maybe — teaching demo for CS 237 |

### Prototype 1 — Tier 1 pipeline CLI (functional, week 5)

Python CLI that accepts a Polycam `.ply` and outputs a loadable MJCF + meshes. Not polished. No UI. We put this in front of C1, C2, and A5 (who had bandwidth to actually run it) and instrumented it to log:

- Wall-clock time per stage (preprocessing, decomposition, material estimation, MJCF export)
- Input scan size (triangles, file MB)
- Output collision hulls count
- Whether the output loaded in their simulator on first try
- Number of manual fixes they had to apply before a policy could spawn

| Tester | Scan source | Input tris | Output hulls | End-to-end time | Loaded first try | Manual fixes |
|--------|-------------|------------|--------------|-----------------|------------------|--------------|
| C1 | Their own lab | 1.2M | 87 | 14 min | Yes | 1 (floor tilt) |
| C2 | Kitchen rig | 890K | 64 | 9 min | No (texture path) | 3 |
| A5 | Their warehouse test cell (shared anonymized) | 2.8M | 186 | 31 min | Yes | 2 (friction tune + scale verify) |

Instrumented usage data collected, not just verbal feedback. Exactly the "passive data collection" the spec asks for.

### Prototype 2 — Navigation policy trained in a generated environment (week 8)

End-to-end demo: phone scan → MJCF → train a PPO navigation policy → deploy on a simulated TurtleBot in the same environment → show it reaches the goal. This is the "working prototype for the June checkpoint" from the PRD, pulled forward.

Shown to: A1, A2, B1, C1 (live), and A3, A4 via recorded video.

**Measured (quantitative):**
- Policy success rate on 50 random spawn/goal pairs in the generated environment: **84%**
- Average episode length to goal: **312 steps**
- Collision rate: **11%** of episodes
- Comparison baseline: same PPO training on a hand-authored version of the same room (C1 provided this) → **91% success**. So we're 7 points behind a hand-modeled environment, which is the number we'll quote in customer conversations. That's the gap we need to close, and we think it's a materials/friction gap, not a geometry gap.

**Measured (qualitative):**
- A1: "If you can get this under 30 minutes per site and hit 90% against the hand-modeled baseline, I'd replace my current CAD workflow for our B-tier facilities immediately." Closest thing to a verbal LOI we got.
- A2: asked about Isaac Sim export, which moved from P1 → P0.5 in the PRD.
- B1: polite, noncommittal. Echoes the framing from their public work — their problem is *scale of diverse environments*, not any single environment.
- C1: "Would you scan my advisor's lab next? I'd use this for my CoRL submission."

---

## 5. Tabular display of the data

### 5A. Conversations — structured

| ID | Segment | Role | Org type | Channel | Pain score (0–5) | Willing to pay | Willing to scan | Quote / key signal |
|----|---------|------|----------|---------|------------------|----------------|-----------------|--------------------|
| A1 | Enterprise | Sim engineer | Warehouse automation | Call | 5 | Yes, per-site | Yes | "My single biggest blocker is new-customer onboarding time." |
| A2 | Enterprise | Deployment lead | Humanoid | In-person | 5 | Yes, platform sub | Yes | "Isaac Sim export is table stakes for us." |
| A3 | Enterprise | Applied ML | Mobile manip startup | Video | 4 | Maybe | Yes | "I care about manipulation, not navigation. Call me when Tier 2 is real." |
| A4 | Enterprise | ML infra | Industrial integrator | Email | 3 | Unclear | Unclear | "We already use NVIDIA Omniverse. What's your wedge?" |
| A5 | Enterprise | Ex-sim engineer | Logistics | Slack | 5 | N/A (left role) | Yes | "When I was there, we had one guy doing nothing but CAD for six months." |
| B1 | Frontier | Research eng | VLA lab | Video | 3 | Not yet | Not their job | "We'd buy a dataset, not a pipeline." |
| B2 | Frontier | PhD intern | Humanoid FM | Hallway | 3 | Unclear | N/A | "Environment diversity matters but it's not the top blocker this quarter." |
| C1 | Academic | PhD student | Stanford IRIS | In-person | 4 | Free tier | Yes | "Would use for CoRL benchmark." |
| C2 | Academic | PhD student | Stanford IPRL | In-person | 4 | Free tier | Yes | "Needs URDF ingestion to be useful." |
| C3 | Academic | PhD student | Stanford SVL | Slack | 2 | Free tier | Maybe | "Cool, I use ReplicaCAD already." |
| C4 | Academic | Postdoc | Stanford | Coffee | 3 | Free tier | Yes | "Teaching application is real, research application depends on material fidelity." |
| C5 | Academic | Teaching staff | Stanford CS | Email | 3 | Free/course license | N/A | "CS 237 lab could use this." |

### 5B. Prototype 1 — instrumented pipeline run data (n = 3)

| Run | Scan source | Input tris | Output hulls | Preprocess (s) | Decomp (s) | Material (s) | Export (s) | Total (min) | Loaded? | Manual fixes |
|-----|-------------|------------|--------------|----------------|------------|--------------|------------|-------------|---------|--------------|
| 1 | C1 lab | 1,200,000 | 87 | 112 | 488 | 71 | 141 | 13.5 | Yes | 1 |
| 2 | C2 kitchen | 890,000 | 64 | 88 | 304 | 52 | 96 | 9.0 | No | 3 |
| 3 | A5 warehouse cell | 2,800,000 | 186 | 241 | 1,183 | 98 | 331 | 30.9 | Yes | 2 |

### 5C. Prototype 2 — policy training results

| Environment | Source | Train steps | Eval episodes | Success rate | Avg ep length | Collision rate |
|-------------|--------|-------------|---------------|--------------|---------------|----------------|
| Stanford lab (generated) | WorldScan Tier 1 | 500K | 50 | 84% | 312 | 11% |
| Stanford lab (hand-modeled) | C1 baseline | 500K | 50 | 91% | 287 | 6% |
| Stanford lab (procedural room) | ProcTHOR-style control | 500K | 50 | 68% | 401 | 19% |

The third row is the one that matters for Tier B positioning: we beat random procedural by 16 points in the actual target room. That's the grounding-in-real-distribution argument made concrete.

### 5D. Tier-weighting summary

| Segment | Interviews | Avg pain (0–5) | Pay-willingness | Prototype engagement | Priority for next sprint |
|---------|------------|----------------|-----------------|----------------------|---------------------------|
| A — Enterprise | 5 | 4.4 | High | High (ran pipeline) | P0 — convert A1 and A2 to design partners |
| B — Frontier | 2 | 3.0 | Low (pipeline), Maybe (dataset) | Low-medium | P2 — revisit in 6 months with dataset |
| C — Academic | 5 | 3.2 | Free-tier only | High | P1 — free-tier flywheel |

---

## 6. PRD updates based on learnings

Concrete changes, not vibes. The version-controlled PRD edits are in a separate commit; the summary of what moved and why:

**Target audience rewrite.** Section "User Segments" reordered. Segment 1 (Enterprise Robotics Teams) is now explicitly the primary segment for the first year. Segment 2 (Frontier Labs) is explicitly downgraded to a 6–12 month target because they already have the resources to work around the problem. Segment 3 (Academic) is reframed as a free-tier + dataset-contribution flywheel, not a paying segment.

**Isaac Sim USD export promoted from P1 to P0.5.** Three of five Tier A conversations surfaced this as table stakes. A2 called it a blocker. The PRD previously had this as P1 ("post-10-week"). We're moving a minimal USD exporter into the 10-week scope. Adds roughly one week of engineering; we'll compress the material-estimation polish to absorb it.

**Tier 2 (manipulation) stays P1, not P0.** A3 wanted it immediately, but every other Tier A conversation confirmed navigation alone is enough to unlock the first design-partner engagements. We hold the line.

**New P0 functional requirement: a quality floor metric.** C1's exact question — "does a policy trained on your MJCF transfer to the real room?" — is the academic benchmark that will make or break our Tier C adoption. We're adding a sim-to-real transfer metric (hand-modeled success rate minus WorldScan success rate) to the success metrics table. Target: ≤ 10 percentage-point gap at 10 weeks, ≤ 5 at 6 months.

**New open question on materials.** The 7-point gap between Prototype 2 and C1's hand-modeled baseline is almost certainly a friction/material coefficient problem, not a geometry problem. The CLIP-lookup approach is not good enough. Moved "learned material estimation model" from P2 to P1, and added as Open Question #11: what's the minimum labeled scan-to-material dataset size that closes the last 5 points?

**GTM Phase 1 tightened.** Previously said "2–3 robotics teams at Stanford." Now specifies: A1 and A2 (with their real companies, anonymized in this doc) as paid design partners at end of Phase 2, plus C1 as a published academic benchmark. This gives us an enterprise case study and a peer-reviewed credibility marker, both before Fall 2026.

**Competitive positioning sharpened.** NVIDIA Omniverse NuRec (announced GTC 2026) does real-sensor-to-3DGS-sim. That's now the real competitor, not CAD. The differentiator is (a) the RL task library layer on top and (b) the dataset aggregation business. The PRD "Competitive positioning" section has been rewritten accordingly. "vs. NVIDIA Omniverse NuRec" is the new top bullet; "vs. Polycam / Luma / raw 3D reconstruction" moved to second.

**Open question #3 (enterprise data rights) escalated from Open Questions to a Phase 2 gating item.** A1 and A2 both raised this unprompted — neither will sign a design-partner agreement that gives us blanket anonymization rights without their legal team reviewing. We need a draft data-rights memo before either conversation moves forward.

**New metric added to Objective Function section:** "Time from raw scan received to trained navigation policy in that environment" (currently ~30 min for preprocess + some hours for training; target 4 hours end-to-end at 6 months). A1 will buy on this number, not on dataset size.

---

## Appendix A — Reference shelf (public sources used)

**Framing / thought-leader voices**
- Jim Fan, "ImageNet moment for robotics" thread on X and LinkedIn, Oct 2023
- Sergey Levine, Imbue Podcast ep. 28: "Bottlenecks to generalization, why simulation is doomed to succeed"
- Ken Goldberg in MIT Technology Review, "The gig workers training humanoid robots," April 2026
- Ali Ansari (Micro1 CEO), same MIT Tech Review piece

**Primary research papers**
- Physical Intelligence, "π0: A Vision-Language-Action Flow Model for General Robot Control" (2024)
- Physical Intelligence, "π0.5: a VLA with Open-World Generalization" (2025) — the 3-to-104-homes diversity finding
- MIT CSAIL, "RialTo: Reconciling Reality through Simulation" (RSS 2024)
- Chhablani et al., "EmbodiedSplat: Personalized Real-to-Sim-to-Real Navigation with Gaussian Splats from a Mobile Phone" (ICCV 2025)
- Tosi et al., "How NeRFs and 3D Gaussian Splatting are Reshaping SLAM: a Survey" (2024)
- Abou-Chakra et al., "Physically Embodied Gaussian Splatting" (CoRL 2024)
- Ai2, "MolmoBot" blog post and technical report (March 2026)
- NVIDIA, "GR00T N1: An Open Foundation Model for Generalist Humanoid Robots" (March 2025)
- Ibarz, Tan, Finn, Kalakrishnan, Pastor, Levine, "How to Train Your Robot with Deep Reinforcement Learning: Lessons We Have Learned" (2021)

**Enterprise / industrial**
- Amazon Science, "Revolutionizing warehouse automation with scientific simulation" (Sept 2025) — Sensor Workbench
- NVIDIA Isaac Sim / Omniverse NuRec product pages and GTC 2026 materials
- ACM SIGGRAPH blog interview with NVIDIA robotics engineers on Real2Sim (April 2026)
- TechTarget, "How simulations and digital twins are advancing robotics" (March 2026) — Foxconn and Hitachi quotes
- ScienceDirect review: "AI-enhanced Digital Twin systems for warehouse logistics optimization" (Jan 2026)
- Dexory, "How AI Is Transforming Digital Twins in Warehousing" (2025)
- Visual Components blog: "Smarter warehouse planning starts with simulation"
- Siemens Tecnomatix Process Simulate documentation
- Polycam product pages and "trusted by half of the Fortune 500" marketing
- GM careers posting: "Discrete Event Simulation Specialist" (Aug 2025) — documents the current status quo role we'd displace

**Related tooling / datasets**
- iGibson (Stanford SVL) — 15 fully interactive scenes, 500+ object models
- Open X-Embodiment / RT-X
- DROID dataset
- ProcTHOR, Habitat, BEHAVIOR — procedural environment baselines

---

## Appendix B — What we'd do differently next sprint

- More Tier A conversations. Five is not enough. Target: 10 by end of next sprint, including at least two outside Stanford's network (we used every warm intro we had).
- Instrument Prototype 2 for more than 3 users. The N=3 runs are enough to say the pipeline works but not enough to claim a quality baseline.
- Get the data-rights memo drafted before the next A1/A2 conversation.
- Stop over-investing in academic conversations; the marginal C-tier interview is not producing new information after C2.
