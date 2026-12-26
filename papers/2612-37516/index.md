# RUA-Arena: Benchmarking Recursive Self-Improvement for Robot-Use Agents

- Paper: [2612.37516](https://arxiv.org/abs/2612.37516v1)
- Authors: Xingwu Zhang, Jingyi Zhang, Yuxi Wei, Fan Feng, Duanyang Du, Changxu Wei, Zhiyu Zheng, Dongzhou Cheng, Xiaojuan Qi, Jiangning Zhang, Jiaxing Huang
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #11 · Score: 0.3788
- Topics: Aerodynamics & CFD

## Abstract

Robot-Use Agents (RUAs) pair a foundation model with a software harness of code, skills, and memory, enabling iterative self-improvement through physical trial and error. Existing robotics benchmarks mainly compare models under one fixed harness or examine self-improvement within a single system, leaving open how competing harnesses transfer beyond their practice environments. We introduce RUA-Arena, a harness-centric benchmark for embodied recursive self-improvement that compares seven harnesses on three base models across four robots and eight indoor scenes, totaling 4,410 evaluation episodes drawn from 539 verified instances. Under a Practice $\rightarrow$ Freeze $\rightarrow$ Transfer protocol, six adaptive harnesses and a zero-shot baseline are evaluated across five targeted shifts in scene, object, task rule, instruction, and embodiment, plus a compositional split, under RGB-only observation and isolated verification. Our evaluations show that self-improvement transfers strongly on capable base models, where the best adaptive harness reaches 68.9% held-out success, but stalls on weaker ones. The leading harness also shifts across base models and under wall-clock time constraints. The project page and leaderboard are available at https://xwzhang221.github.io/RUA-Arena/.

## Summary (pipeline, original wording)

- **Problem:** Robot-Use Agents (RUAs) pair a foundation model with a software harness of code, skills, and memory, enabling iterative self-improvement through physical trial and error.
- **Method:** We introduce RUA-Arena, a harness-centric benchmark for embodied recursive self-improvement that compares seven harnesses on three base models across four robots and eight indoor scenes, totaling 4,410 evaluation episodes drawn from 539 verified instances.
- **Key result:** Robot-Use Agents (RUAs) pair a foundation model with a software harness of code, skills, and memory, enabling iterative self-improvement through physical trial and error.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $\rightarrow$; $\rightarrow$
- **Source:** https://arxiv.org/abs/2612.37516v1
- **Key numbers:**
  - 410 reported value — We introduce RUA-Arena, a harness-centric benchmark for embodied recursive self-improvement that compares seven harnesses on three base models across four robots and eight indoor scenes, totaling 4,41 (source: https://arxiv.org/abs/2612.37516v1)
  - 539 reported value — We introduce RUA-Arena, a harness-centric benchmark for embodied recursive self-improvement that compares seven harnesses on three base models across four robots and eight indoor scenes, totaling 4,41 (source: https://arxiv.org/abs/2612.37516v1)
  - 68.9 reported value (%) — Our evaluations show that self-improvement transfers strongly on capable base models, where the best adaptive harness reaches 68.9% held-out success, but stalls on weaker ones. (source: https://arxiv.org/abs/2612.37516v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: benchmark
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We introduce RUA-Arena, a harness-centric benchmark for embodied recursive self-improvement that compares seven harnesses on three base models across four robots and eight indoor scenes, totaling 4,410 evaluation episode
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
