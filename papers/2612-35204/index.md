# HoloAgent-1 Technical Report

- Paper: [2612.35204](https://arxiv.org/abs/2612.35204v1)
- Authors: Xiaolin Zhou, Tingyang Xiao, Pengna Li, Jialiang Han, Boyang Yu, Zhijie Ni, Liu Liu, Yucheng Wang, Zhizhong Su
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #45 · Score: 0.2892
- Topics: Guidance, Navigation & Control, Aerodynamics & CFD

## Abstract

HoloAgent-0 demonstrated how large language models can orchestrate expert skills and learned policies for long-horizon robotic tasks. However, the model focused on initial planning, leaving most subsequent decisions to predefined workflows. We introduce HoloAgent-1, a unified Robot-Use Agent (RUA) framework for navigation and manipulation. Throughout execution, the model uses observations, tool feedback, and task memory to decide whether to advance to the next subtask, recover from failure, or replan. In heterogeneous teams, a main agent assigns subtasks according to robot capabilities and task dependencies, while robot subagents manage local execution. Shared tools and environment adapters support the same Harness in simulation and real-world deployment. Execution records enable offline recursive self-improvement (RSI) of the Harness. On navigation benchmarks, HoloAgent-1 with HoloNav-0 achieves 93% success on the R2R-CE Rand100 development set and 70.83% on HM3D-OVON-120 at 0.25 m, comparable overall to human performance. On the full 2,100-episode RoboDojo benchmark, HoloAgent-1 with HWM-0 raises the five-dimension mean success rate from 41.72% to 51.18% and the mean progress score from 48.41 to 58.24 over standalone HWM-0. In a complex real-world laundry workflow, HoloAgent-1 coordinates five robots of three types across 15 interdependent subtasks, dynamically scheduling parallel execution and cross-robot handoffs based on execution evidence.

## Summary (pipeline, original wording)

- **Problem:** However, the model focused on initial planning, leaving most subsequent decisions to predefined workflows.
- **Method:** We introduce HoloAgent-1, a unified Robot-Use Agent (RUA) framework for navigation and manipulation.
- **Key result:** HoloAgent-0 demonstrated how large language models can orchestrate expert skills and learned policies for long-horizon robotic tasks.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, the model focused on initial planning, leaving most subsequent decisions to predefined workflows.; Throughout execution, the model uses observations, tool feedback, and task memory to decide whether to advance to the next subtask, recover from failure, or replan.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.35204v1
- **Key numbers:**
  - 93 reported value (%) — On navigation benchmarks, HoloAgent-1 with HoloNav-0 achieves 93% success on the R2R-CE Rand100 development set and 70.83% on HM3D-OVON-120 at 0.25 m, comparable overall to human performance. (source: https://arxiv.org/abs/2612.35204v1)
  - 70.83 reported value (%) — On navigation benchmarks, HoloAgent-1 with HoloNav-0 achieves 93% success on the R2R-CE Rand100 development set and 70.83% on HM3D-OVON-120 at 0.25 m, comparable overall to human performance. (source: https://arxiv.org/abs/2612.35204v1)
  - 120 reported value — On navigation benchmarks, HoloAgent-1 with HoloNav-0 achieves 93% success on the R2R-CE Rand100 development set and 70.83% on HM3D-OVON-120 at 0.25 m, comparable overall to human performance. (source: https://arxiv.org/abs/2612.35204v1)
  - 0.25 reported value — On navigation benchmarks, HoloAgent-1 with HoloNav-0 achieves 93% success on the R2R-CE Rand100 development set and 70.83% on HM3D-OVON-120 at 0.25 m, comparable overall to human performance. (source: https://arxiv.org/abs/2612.35204v1)
  - 100 reported value — On the full 2,100-episode RoboDojo benchmark, HoloAgent-1 with HWM-0 raises the five-dimension mean success rate from 41.72% to 51.18% and the mean progress score from 48.41 to 58.24 over standalone H (source: https://arxiv.org/abs/2612.35204v1)
  - 41.72 reported value (%) — On the full 2,100-episode RoboDojo benchmark, HoloAgent-1 with HWM-0 raises the five-dimension mean success rate from 41.72% to 51.18% and the mean progress score from 48.41 to 58.24 over standalone H (source: https://arxiv.org/abs/2612.35204v1)

## Buildability

- Method family: kalman_navigation
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (kalman_navigation)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (kalman_navigation); +1: practical cues: benchmark, deploy
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We introduce HoloAgent-1, a unified Robot-Use Agent (RUA) framework for navigation and manipulation.; Throughout execution, the model uses observations, tool feedback, and task memory to decide whether to advance to the next subtask, recover from failure, or replan.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template kalman_navigation
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
