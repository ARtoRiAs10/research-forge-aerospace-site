# REPEAT: A Real-World Evaluation Platform for Extensive Autonomous Trials

- Paper: [2612.30665](https://arxiv.org/abs/2612.30665v1)
- Authors: Johannes Hechtl, William Hebberd, Cesar Maximiliano Colmonero Martinez, Momen Khalil, Philine Meister, Philipp Schmitt, Ioannis Havoutis, Wolfram Burgard
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #11 · Score: 0.3142
- Topics: UAV & Autonomy, ML for Flight Dynamics, Aerodynamics & CFD, Structures & Composites

## Abstract

Evaluating robot policies at the reliability levels required for industrial deployment demands thousands of consecutive real-world episodes, a scale made impractical by the human labor of manual environment resets. We present REPEAT, a Real-World Evaluation Platform for Extensive Autonomous Trials, built around a suite of self-resetting manipulation tasks that eliminate per-episode human intervention on successful rollouts. REPEAT comprises five tasks spanning contact-rich insertion (Cube in Hole, USB Plugging), deformable object manipulation (Cloth Flattening, Rubber Band Routing), and sequential pick-and-place (Cube Stacking), each with programmatic success detection that ensures objective, operator-independent success measurement, and a fully automated reset mechanism that triggers on success. By fixing the initial-state distribution through the reset mechanism rather than the operator, REPEAT also guarantees identical scene conditions across demonstrations and policy rollouts, removing a key source of evaluation variance. We benchmark $π_{0.5}$ in two inference modes across all tasks, and additionally demonstrate that REPEAT's high-throughput infrastructure enables practical real-world reinforcement learning: we collect 700 autonomous rollouts for online RL fine-tuning of $π_{0.5}$ on the Cube in Hole task with minimal human involvement. All task designs, 3D-printable hardware files, and evaluation code will be released publicly to enable reproducible benchmarking in any lab.

## Summary (pipeline, original wording)

- **Problem:** Evaluating robot policies at the reliability levels required for industrial deployment demands thousands of consecutive real-world episodes, a scale made impractical by the human labor of manual environment resets.
- **Method:** We present REPEAT, a Real-World Evaluation Platform for Extensive Autonomous Trials, built around a suite of self-resetting manipulation tasks that eliminate per-episode human intervention on successful rollouts.
- **Key result:** We benchmark $π_{0.5}$ in two inference modes across all tasks, and additionally demonstrate that REPEAT's high-throughput infrastructure enables practical real-world reinforcement learning: we collect 700 autonomous rollouts for online RL fine-tuning of $π_{0.5}$ on the Cube in Hole task with minimal human involvement.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** We present REPEAT, a Real-World Evaluation Platform for Extensive Autonomous Trials, built around a suite of self-resetting manipulation tasks that eliminate per-episode human intervention on successful rollouts.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $π_{0.5}$; $π_{0.5}$
- **Source:** https://arxiv.org/abs/2612.30665v1
- **Key numbers:**
  - 0.5 reported value — We benchmark $π_{0.5}$ in two inference modes across all tasks, and additionally demonstrate that REPEAT's high-throughput infrastructure enables practical real-world reinforcement learning: we collec (source: https://arxiv.org/abs/2612.30665v1)
  - 700 reported value — We benchmark $π_{0.5}$ in two inference modes across all tasks, and additionally demonstrate that REPEAT's high-throughput infrastructure enables practical real-world reinforcement learning: we collec (source: https://arxiv.org/abs/2612.30665v1)
  - 0.5 reported value — We benchmark $π_{0.5}$ in two inference modes across all tasks, and additionally demonstrate that REPEAT's high-throughput infrastructure enables practical real-world reinforcement learning: we collec (source: https://arxiv.org/abs/2612.30665v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: design, benchmark, deploy
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Evaluating robot policies at the reliability levels required for industrial deployment demands thousands of consecutive real-world episodes, a scale made impractical by the human labor of manual environment resets.; We present REPEAT, a Real-World Evaluation Platform for Extensive Autonomous Trials, built around a suite of self-resetting manipulation tasks that eliminate per-episode human intervention on successful rollouts.; By fixing the initial-state distribution through the reset mechanism rather than the operator, REPEAT also guarantees identical scene conditions across demonstrations and policy rollouts, removing a key source of evaluat; We benchmark $π_{0.5}$ in two inference modes across all tasks, and additionally demonstrate that REPEAT's high-throughput infrastructure enables practical real-world reinforcement learning: we collect 700 autonomous rol
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
