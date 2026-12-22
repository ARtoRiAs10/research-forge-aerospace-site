# RoboVIF: Do Robots Follow What They Are Shown?

- Paper: [2612.35352](https://arxiv.org/abs/2612.35352v1)
- Authors: Yuyang Liu, Xueguang Lyu, Yang Gao
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #59 · Score: 0.2800
- Topics: Aerodynamics & CFD

## Abstract

A demonstration can communicate both what to do and how to do it, including spatial and procedural details that are cumbersome to express in words. We formally study visual instruction following (VIF): inferring the task requirements conveyed by a visual demonstration and fulfilling them in the agent's own environment. A robot can complete a familiar task without following the demonstration at all. The real test is whether changing the demonstration changes its behavior as intended---and whether that intent survives a change of scene. This calls for a benchmark that systematically varies both visual instructions and execution environments. We therefore introduce RoboVIF, a benchmark designed to put these abilities to the test across diverse robotic manipulation tasks. RoboVIF covers 22 robotic manipulation families of tasks, with over 10M distinct missions. By design, we pair each execution environment with multiple distinct visual instructions that specify different missions, so RoboVIF tests whether a policy follows the specified intent rather than relying on environment cues. RoboVIF also enables the robotics community to separately evaluate generalization to unseen environments and to missions not encountered during training. With evaluations of representative robot policies, RoboVIF provides the community with a shared testbed for advancing visual instruction following toward more general embodied intelligence.

## Summary (pipeline, original wording)

- **Problem:** A demonstration can communicate both what to do and how to do it, including spatial and procedural details that are cumbersome to express in words.
- **Method:** We formally study visual instruction following (VIF): inferring the task requirements conveyed by a visual demonstration and fulfilling them in the agent's own environment.
- **Key result:** RoboVIF covers 22 robotic manipulation families of tasks, with over 10M distinct missions.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.35352v1
- **Key numbers:**
  - 22 reported value — RoboVIF covers 22 robotic manipulation families of tasks, with over 10M distinct missions. (source: https://arxiv.org/abs/2612.35352v1)
  - 10 reported value (M) — RoboVIF covers 22 robotic manipulation families of tasks, with over 10M distinct missions. (source: https://arxiv.org/abs/2612.35352v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: design, benchmark
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We formally study visual instruction following (VIF): inferring the task requirements conveyed by a visual demonstration and fulfilling them in the agent's own environment.; We therefore introduce RoboVIF, a benchmark designed to put these abilities to the test across diverse robotic manipulation tasks.; By design, we pair each execution environment with multiple distinct visual instructions that specify different missions, so RoboVIF tests whether a policy follows the specified intent rather than relying on environment 
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
