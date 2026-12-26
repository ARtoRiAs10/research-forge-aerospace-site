# From Policies to Systems: Characterizing and Optimizing Embodied AI Execution with EmbodiedPerf

- Paper: [2612.40954](https://arxiv.org/abs/2612.40954v1)
- Authors: Yichong Zhang, Jiayi Qian, Yanxiang Zhu, Zizhuo Wang, Jason Jabbour, Zishen Wan
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #41 · Score: 0.3059
- Topics: Guidance, Navigation & Control, Aerodynamics & CFD

## Abstract

Embodied AI policies are increasingly capable, but their growing computational demands strain robots' limited onboard compute and energy budgets. Improving efficiency requires a systematic understanding of execution costs and bottlenecks. Yet existing evaluations (1) lack comparable measurement, (2) overlook co-execution interference between high-level policies and low-level control, and (3) often use inference metrics as a proxy for task-level efficiency. As a result, published efficiency numbers are hard to compare and hide control delays and task costs. We present EmbodiedPerf, a benchmark suite and methodology for comparable, interference-aware, and task-grounded efficiency evaluation. It covers manipulation, whole-body control, and co-execution across diverse task suites, runtimes, and server and edge platforms. Its unified contract standardizes inference- and task-level latency and energy measurements alongside task outcomes. Characterizing these workloads reveals insights that guide two applications: a performance model linking operator- and inference-level costs to task efficiency, and Policy Backbone, a runtime that coordinates policies on a shared GPU. Given measured call and action counts, the model captures the effects of four optimizations with task-latency and energy errors within 11.2% and 3.1%. Relative to uncoordinated co-execution on the same backends, Policy Backbone reduces control P99 response time by up to $5.8\times$ on Jetson Thor, $3.0\times$ on H100, and $2.8\times$ on Jetson Orin, and raises a humanoid controller's landing success in closed-loop simulation from 28 to 47 of 50 trials. Together, EmbodiedPerf and its applications provide a common basis for measuring, understanding, and improving the efficiency of embodied AI systems. Project page: https://wan-research-group.github.io/EmbodiedPerf/.

## Summary (pipeline, original wording)

- **Problem:** Embodied AI policies are increasingly capable, but their growing computational demands strain robots' limited onboard compute and energy budgets.
- **Method:** We present EmbodiedPerf, a benchmark suite and methodology for comparable, interference-aware, and task-grounded efficiency evaluation.
- **Key result:** Yet existing evaluations (1) lack comparable measurement, (2) overlook co-execution interference between high-level policies and low-level control, and (3) often use inference metrics as a proxy for task-level efficiency.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $5.8\times$; $3.0\times$; $2.8\times$
- **Source:** https://arxiv.org/abs/2612.40954v1
- **Key numbers:**
  - 11.2 reported value (%) — Given measured call and action counts, the model captures the effects of four optimizations with task-latency and energy errors within 11.2% and 3.1%. (source: https://arxiv.org/abs/2612.40954v1)
  - 3.1 reported value (%) — Given measured call and action counts, the model captures the effects of four optimizations with task-latency and energy errors within 11.2% and 3.1%. (source: https://arxiv.org/abs/2612.40954v1)
  - 5.8 reported value — Relative to uncoordinated co-execution on the same backends, Policy Backbone reduces control P99 response time by up to $5.8\times$ on Jetson Thor, $3.0\times$ on H100, and $2.8\times$ on Jetson Orin, (source: https://arxiv.org/abs/2612.40954v1)
  - 3.0 reported value — Relative to uncoordinated co-execution on the same backends, Policy Backbone reduces control P99 response time by up to $5.8\times$ on Jetson Thor, $3.0\times$ on H100, and $2.8\times$ on Jetson Orin, (source: https://arxiv.org/abs/2612.40954v1)
  - 2.8 reported value — Relative to uncoordinated co-execution on the same backends, Policy Backbone reduces control P99 response time by up to $5.8\times$ on Jetson Thor, $3.0\times$ on H100, and $2.8\times$ on Jetson Orin, (source: https://arxiv.org/abs/2612.40954v1)
  - 28 reported value — Relative to uncoordinated co-execution on the same backends, Policy Backbone reduces control P99 response time by up to $5.8\times$ on Jetson Thor, $3.0\times$ on H100, and $2.8\times$ on Jetson Orin, (source: https://arxiv.org/abs/2612.40954v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: control, optimization, benchmark
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: We present EmbodiedPerf, a benchmark suite and methodology for comparable, interference-aware, and task-grounded efficiency evaluation.; Relative to uncoordinated co-execution on the same backends, Policy Backbone reduces control P99 response time by up to $5.8\times$ on Jetson Thor, $3.0\times$ on H100, and $2.8\times$ on Jetson Orin, and raises a humano
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
