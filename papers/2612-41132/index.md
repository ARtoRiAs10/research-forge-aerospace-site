# COLD: Correcting Open-Loop Dexterous Trajectories from Reinforcement Learning with LLMs and Human Feedback

- Paper: [2612.41132](https://arxiv.org/abs/2612.41132v1)
- Authors: Xing Liu, Jun Wan, Haochen Liu, Zhenyu Zou, Yunlong Dong
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #54 · Score: 0.2980
- Topics: UAV & Autonomy, ML for Flight Dynamics, Guidance, Navigation & Control

## Abstract

Dexterous trajectories learned by reinforcement learning in simulation often fail on the real robot because of small contact and alignment errors. They are easy to see but hard to turn into corrections of a high-dimensional joint trajectory. We present COLD, which corrects such trajectories with a large language model and human feedback, without retraining the policy. In each iteration, the robot replays the current trajectory open loop, and the operator says in one or two sentences what went wrong. The model analyzes the recorded video, point clouds, and joint data, finds the cause, and outputs a checked change of the trajectory. We demonstrate COLD on a long-horizon, contact-rich assembly task with a 7-DoF arm and a 16-DoF hand: the robot grasps a table leg, aligns and inserts it, releases and repositions the hand, and screws the leg in. Success is difficult because a small error in one stage can make all later stages fail. Seven edits, with a total of 40 real runs, extended the trajectory from grasping and carrying to the full 52 s task. Within two of these edits, insertion improved from 0/5 to 3/3 runs. The robot first completed the whole task 2 h 24 min after the first trial, turning the leg by about 460 degrees and leaving it 3.6 degrees from vertical. These results demonstrate the broad potential of large language models for solving the sim-to-real problem of reinforcement learning in long-horizon dexterous manipulation.

## Summary (pipeline, original wording)

- **Problem:** These results demonstrate the broad potential of large language models for solving the sim-to-real problem of reinforcement learning in long-horizon dexterous manipulation.
- **Method:** We present COLD, which corrects such trajectories with a large language model and human feedback, without retraining the policy.
- **Key result:** We demonstrate COLD on a long-horizon, contact-rich assembly task with a 7-DoF arm and a 16-DoF hand: the robot grasps a table leg, aligns and inserts it, releases and repositions the hand, and screws the leg in.
- **Claimed novelty:** The robot first completed the whole task 2 h 24 min after the first trial, turning the leg by about 460 degrees and leaving it 3.6 degrees from vertical.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Dexterous trajectories learned by reinforcement learning in simulation often fail on the real robot because of small contact and alignment errors.; Success is difficult because a small error in one stage can make all later stages fail.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.41132v1
- **Key numbers:**
  - 16 reported value — We demonstrate COLD on a long-horizon, contact-rich assembly task with a 7-DoF arm and a 16-DoF hand: the robot grasps a table leg, aligns and inserts it, releases and repositions the hand, and screws (source: https://arxiv.org/abs/2612.41132v1)
  - 40 reported value — Seven edits, with a total of 40 real runs, extended the trajectory from grasping and carrying to the full 52 s task. (source: https://arxiv.org/abs/2612.41132v1)
  - 52 reported value (s) — Seven edits, with a total of 40 real runs, extended the trajectory from grasping and carrying to the full 52 s task. (source: https://arxiv.org/abs/2612.41132v1)
  - 24 reported value — The robot first completed the whole task 2 h 24 min after the first trial, turning the leg by about 460 degrees and leaving it 3.6 degrees from vertical. (source: https://arxiv.org/abs/2612.41132v1)
  - 460 reported value — The robot first completed the whole task 2 h 24 min after the first trial, turning the leg by about 460 degrees and leaving it 3.6 degrees from vertical. (source: https://arxiv.org/abs/2612.41132v1)
  - 3.6 reported value — The robot first completed the whole task 2 h 24 min after the first trial, turning the leg by about 460 degrees and leaving it 3.6 degrees from vertical. (source: https://arxiv.org/abs/2612.41132v1)

## Buildability

- Method family: six_dof_flight_sim
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (six_dof_flight_sim)
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (six_dof_flight_sim)
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: Dexterous trajectories learned by reinforcement learning in simulation often fail on the real robot because of small contact and alignment errors.; We present COLD, which corrects such trajectories with a large language model and human feedback, without retraining the policy.; We demonstrate COLD on a long-horizon, contact-rich assembly task with a 7-DoF arm and a 16-DoF hand: the robot grasps a table leg, aligns and inserts it, releases and repositions the hand, and screws the leg in.; The robot first completed the whole task 2 h 24 min after the first trial, turning the leg by about 460 degrees and leaving it 3.6 degrees from vertical.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template six_dof_flight_sim
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
