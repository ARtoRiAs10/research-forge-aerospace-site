# A Cross-Embodiment Agent for Humanoid Loco-Manipulation

- Paper: [2612.35138](https://arxiv.org/abs/2612.35138v1)
- Authors: Jun Xue, Wei Zhang
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #58 · Score: 0.2802
- Topics: Guidance, Navigation & Control, Aerodynamics & CFD

## Abstract

We study how a single agent coordinates locomotion and manipulation on simulated bipedal humanoids and wheeled robots. Given onboard observations, GPT-6.3 Astra issues direct commands or writes programs that respond to sensor feedback. Across 10 simulation benchmarks, the agent passed 72 of 145 tasks (49.66%) with one seed per task and no vision-language-action policy. We used benchmark task predicates under local budgets and termination rules that differ from published protocols. Programs accounted for 96.0% of tool calls. In 5,315 action receipts, we found evidence contradicting at least one expected effect in 30 successful episodes. Conversely, 52 unsuccessful episodes included a verified effect. In a separate LocoMan study without programs or task skills, the model passed 3 of 6 trials with a balance controller. We compare successful transport with failed grasps to examine when contact timing, visual feedback and whole-body support matter.

## Summary (pipeline, original wording)

- **Problem:** We study how a single agent coordinates locomotion and manipulation on simulated bipedal humanoids and wheeled robots.
- **Method:** Given onboard observations, GPT-6.3 Astra issues direct commands or writes programs that respond to sensor feedback.
- **Key result:** Given onboard observations, GPT-6.3 Astra issues direct commands or writes programs that respond to sensor feedback.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** We compare successful transport with failed grasps to examine when contact timing, visual feedback and whole-body support matter.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.35138v1
- **Key numbers:**
  - 6.3 reported value — Given onboard observations, GPT-6.3 Astra issues direct commands or writes programs that respond to sensor feedback. (source: https://arxiv.org/abs/2612.35138v1)
  - 10 reported value — Across 10 simulation benchmarks, the agent passed 72 of 145 tasks (49.66%) with one seed per task and no vision-language-action policy. (source: https://arxiv.org/abs/2612.35138v1)
  - 72 reported value — Across 10 simulation benchmarks, the agent passed 72 of 145 tasks (49.66%) with one seed per task and no vision-language-action policy. (source: https://arxiv.org/abs/2612.35138v1)
  - 145 reported value — Across 10 simulation benchmarks, the agent passed 72 of 145 tasks (49.66%) with one seed per task and no vision-language-action policy. (source: https://arxiv.org/abs/2612.35138v1)
  - 49.66 reported value (%) — Across 10 simulation benchmarks, the agent passed 72 of 145 tasks (49.66%) with one seed per task and no vision-language-action policy. (source: https://arxiv.org/abs/2612.35138v1)
  - 96.0 reported value (%) — Programs accounted for 96.0% of tool calls. (source: https://arxiv.org/abs/2612.35138v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: control, benchmark
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We study how a single agent coordinates locomotion and manipulation on simulated bipedal humanoids and wheeled robots.; We used benchmark task predicates under local budgets and termination rules that differ from published protocols.; In 5,315 action receipts, we found evidence contradicting at least one expected effect in 30 successful episodes.; We compare successful transport with failed grasps to examine when contact timing, visual feedback and whole-body support matter.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
