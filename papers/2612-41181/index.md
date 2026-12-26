# When Should Robot-Use Agents Forget?

- Paper: [2612.41181](https://arxiv.org/abs/2612.41181v1)
- Authors: Yi Zhang, Linseng Zhang, Xiqiao Xiong, Xiang Fan, Hongwei Du
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #14 · Score: 0.3758
- Topics: Aerodynamics & CFD

## Abstract

Robot-use agents rely on dialogue history to track task progress, yet when the physical state changes mid-task, outdated dialogue contradicts reality and can hurt execution. Using grasp validity as a clean testbed to isolate when dialogue helps or hurts, we introduce counterfactual post-grasp branching, comparing retained versus cleared dialogue from identical states and fresh cameras when a grasp holds or slips. On a balanced mix of physics-driven slips and intact holds for our primary robot-use policy, clearing dialogue changes overall success by just 1.15 percentage points, masking a 44.3-point gain after slips and a 42.0-point loss on intact grasps. Across model scales and agent families, clearing stale dialogue improves pooled slip recovery for each evaluated policy, while its cost on intact grasps varies widely. Diagnostics reveal three mechanisms: retained dialogue keeps agents following stale plans instead of restarting from fresh views, biases visual checks toward holding despite informative frozen vision, and drains step budgets when clearing is delayed. Guided by these findings, Anchor Preemption uses frozen vision to halt motion and clear stale dialogue mid-move, raising closed-loop task success on scheduled slip episodes from 12.1% to 64.3%. Its Pure-Visual variant transfers zero-shot across larger model scales and distinct agent families without policy retraining. Auditing toolkit: https://github.com/yikise/RUA-Forget.

## Summary (pipeline, original wording)

- **Problem:** Robot-use agents rely on dialogue history to track task progress, yet when the physical state changes mid-task, outdated dialogue contradicts reality and can hurt execution.
- **Method:** Using grasp validity as a clean testbed to isolate when dialogue helps or hurts, we introduce counterfactual post-grasp branching, comparing retained versus cleared dialogue from identical states and fresh cameras when a grasp holds or slips.
- **Key result:** On a balanced mix of physics-driven slips and intact holds for our primary robot-use policy, clearing dialogue changes overall success by just 1.15 percentage points, masking a 44.3-point gain after slips and a 42.0-point loss on intact grasps.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.41181v1
- **Key numbers:**
  - 1.15 reported value (percent) — On a balanced mix of physics-driven slips and intact holds for our primary robot-use policy, clearing dialogue changes overall success by just 1.15 percentage points, masking a 44.3-point gain after s (source: https://arxiv.org/abs/2612.41181v1)
  - 44.3 reported value — On a balanced mix of physics-driven slips and intact holds for our primary robot-use policy, clearing dialogue changes overall success by just 1.15 percentage points, masking a 44.3-point gain after s (source: https://arxiv.org/abs/2612.41181v1)
  - 42.0 reported value — On a balanced mix of physics-driven slips and intact holds for our primary robot-use policy, clearing dialogue changes overall success by just 1.15 percentage points, masking a 44.3-point gain after s (source: https://arxiv.org/abs/2612.41181v1)
  - 12.1 reported value (%) — Guided by these findings, Anchor Preemption uses frozen vision to halt motion and clear stale dialogue mid-move, raising closed-loop task success on scheduled slip episodes from 12.1% to 64.3%. (source: https://arxiv.org/abs/2612.41181v1)
  - 64.3 reported value (%) — Guided by these findings, Anchor Preemption uses frozen vision to halt motion and clear stale dialogue mid-move, raising closed-loop task success on scheduled slip episodes from 12.1% to 64.3%. (source: https://arxiv.org/abs/2612.41181v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: diagnostic
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Using grasp validity as a clean testbed to isolate when dialogue helps or hurts, we introduce counterfactual post-grasp branching, comparing retained versus cleared dialogue from identical states and fresh cameras when a; On a balanced mix of physics-driven slips and intact holds for our primary robot-use policy, clearing dialogue changes overall success by just 1.15 percentage points, masking a 44.3-point gain after slips and a 42.0-poin; Diagnostics reveal three mechanisms: retained dialogue keeps agents following stale plans instead of restarting from fresh views, biases visual checks toward holding despite informative frozen vision, and drains step bud; Guided by these findings, Anchor Preemption uses frozen vision to halt motion and clear stale dialogue mid-move, raising closed-loop task success on scheduled slip episodes from 12.1% to 64.3%.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
