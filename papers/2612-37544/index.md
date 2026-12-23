# Decouple to Plan, Recouple to Control: Long Horizon Goal Reaching using a World Model

- Paper: [2612.37544](https://arxiv.org/abs/2612.37544v1)
- Authors: Ciem Cornelissen, David Vander Mijnsbrugge, Pieter Simoens
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #47 · Score: 0.2883
- Topics: Guidance, Navigation & Control, Orbital Mechanics, Aerodynamics & CFD

## Abstract

World models can plan towards goals a few steps away, but a goal far away requires knowing where to go over the whole distance and how to act along the way. Existing methods answer both by training additional models. We show that two components suffice. A diffusion planner, trained on observations without actions, proposes several paths to the goal, and a frozen world model turns them into actions through standard model predictive control. Combining the two is not trivial: the planner does not know the dynamics, and the actions can move the learned state in only a few directions at a time. We address this with two signals computed while acting. How much the planner's paths disagree tells the controller which parts of a path to follow closely. The world model tells which part of the gap to the path the actions can close within their limits, which sets how far ahead to aim and which path the system is on. On four simulated tasks with goals a full demonstration away and a DROID 3D robotic manipulation benchmark in Isaac Lab, the method reaches the highest average success, recovers from mid-episode perturbations, gains further from a better world model, and runs faster than searching over actions.

## Summary (pipeline, original wording)

- **Problem:** We address this with two signals computed while acting.
- **Method:** We show that two components suffice.
- **Key result:** On four simulated tasks with goals a full demonstration away and a DROID 3D robotic manipulation benchmark in Isaac Lab, the method reaches the highest average success, recovers from mid-episode perturbations, gains further from a better world model, and runs faster than searching over actions.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.37544v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: control, benchmark, fast
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: World models can plan towards goals a few steps away, but a goal far away requires knowing where to go over the whole distance and how to act along the way.; Existing methods answer both by training additional models.; We show that two components suffice.; We address this with two signals computed while acting.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
