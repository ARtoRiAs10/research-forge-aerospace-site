# Mimic-Free Humanoid Loco-Manipulation via Agentic Reset Synthesis

- Paper: [2612.31359](https://arxiv.org/abs/2612.31359v1)
- Authors: Yifan Lin, Bowen Li, Ziyong Ma, Patrick Yin, Wenshan Wang, Sebastian Scherer
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #42 · Score: 0.2733
- Topics: Guidance, Navigation & Control, UAV & Autonomy, ML for Flight Dynamics, Aerodynamics & CFD

## Abstract

Learning humanoid loco-manipulation often relies on task-specific motion references and imitation-based training. Collecting or generating these references is costly, and generalizing to diverse start and goal configurations may require strategies beyond those demonstrated. Initializing reinforcement learning from diverse intermediate task states offers a way to explore alternative strategies in simulation. We hypothesize that when learning contact-rich skills on high-degree-of-freedom robots, the benefit of diverse resets depends on the range of intermediate interactions the robot can sustain as the policy takes control. We propose ResetBot, an agentic approach to learning goal-conditioned whole-body skills without task-specific motion references. At its core, agentic reset synthesis uses a coding agent to generate and validate forceful resets across the task's operating envelope. Each reset restores actuator targets and low-level controller history alongside the physical state of the robot and scene, preserving the effort needed to sustain load-bearing contacts. From these states, the policy explores in Cartesian space using a frozen behavior foundation model as a balance prior. Across diverse humanoid loco-manipulation tasks, we train policies with a shared reward. We evaluate ResetBot against baselines and study its learning dynamics. We further assessed sim-to-real transfer of the learned policy on a physical humanoid.

## Summary (pipeline, original wording)

- **Problem:** Learning humanoid loco-manipulation often relies on task-specific motion references and imitation-based training.
- **Method:** We propose ResetBot, an agentic approach to learning goal-conditioned whole-body skills without task-specific motion references.
- **Key result:** We further assessed sim-to-real transfer of the learned policy on a physical humanoid.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.31359v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: control
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We hypothesize that when learning contact-rich skills on high-degree-of-freedom robots, the benefit of diverse resets depends on the range of intermediate interactions the robot can sustain as the policy takes control.; We propose ResetBot, an agentic approach to learning goal-conditioned whole-body skills without task-specific motion references.; Across diverse humanoid loco-manipulation tasks, we train policies with a shared reward.; We evaluate ResetBot against baselines and study its learning dynamics.; We further assessed sim-to-real transfer of the learned policy on a physical humanoid.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
