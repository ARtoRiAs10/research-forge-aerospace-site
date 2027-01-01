# Beyond Raw Simulation FPS: Durable Multi-Solver Physics-State Production on Multi-GPU Nodes

- Paper: [2612.48625](https://arxiv.org/abs/2612.48625v1)
- Authors: Sida He
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #8 · Score: 0.3869
- Topics: Guidance, Navigation & Control, Aerodynamics & CFD

## Abstract

How fast can GPU simulators generate training data for robot policies and physical world models? We measure seconds of validated trajectories committed to disk per GPU-hour. Across rigid, soft-body, and cloth workloads on eight NVIDIA A800 GPUs, we find that tuned cloth simulation outpaces storage and that cloning parallel environments masks this bottleneck. Randomizing initial poses reduces lossless compression ratios from 7.07x to 1.13x on cloth and from 14.75x to 1.07x on a small Incremental Potential Contact (IPC) scene. Switching solvers costs 15-30 s per scene rebuild, making frequent work stealing expensive. We present HetOpt, which combines per-solver data contracts and standalone verification with targeted solver optimizations, asynchronous persistence, and affinity-aware scheduling. In 100-step cloth runs, HetOpt achieves 1.79x the durable throughput of a tuned native baseline (2.97x the default). Over 60 s, asynchronous persistence sustains 2.00x the throughput of synchronous writes on cloth and 1.324x on rigid bodies. When demand shifts in a 180 s mixed workload, HetOpt improves durable throughput by 19.0% and the quota cycle rate by 10.5% over static proportional allocation.

## Summary (pipeline, original wording)

- **Problem:** How fast can GPU simulators generate training data for robot policies and physical world models?
- **Method:** We present HetOpt, which combines per-solver data contracts and standalone verification with targeted solver optimizations, asynchronous persistence, and affinity-aware scheduling.
- **Key result:** Across rigid, soft-body, and cloth workloads on eight NVIDIA A800 GPUs, we find that tuned cloth simulation outpaces storage and that cloning parallel environments masks this bottleneck.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.48625v1
- **Key numbers:**
  - 7.07 reported value (x) — Randomizing initial poses reduces lossless compression ratios from 7.07x to 1.13x on cloth and from 14.75x to 1.07x on a small Incremental Potential Contact (IPC) scene. (source: https://arxiv.org/abs/2612.48625v1)
  - 1.13 reported value (x) — Randomizing initial poses reduces lossless compression ratios from 7.07x to 1.13x on cloth and from 14.75x to 1.07x on a small Incremental Potential Contact (IPC) scene. (source: https://arxiv.org/abs/2612.48625v1)
  - 14.75 reported value (x) — Randomizing initial poses reduces lossless compression ratios from 7.07x to 1.13x on cloth and from 14.75x to 1.07x on a small Incremental Potential Contact (IPC) scene. (source: https://arxiv.org/abs/2612.48625v1)
  - 1.07 reported value (x) — Randomizing initial poses reduces lossless compression ratios from 7.07x to 1.13x on cloth and from 14.75x to 1.07x on a small Incremental Potential Contact (IPC) scene. (source: https://arxiv.org/abs/2612.48625v1)
  - 15 reported value — Switching solvers costs 15-30 s per scene rebuild, making frequent work stealing expensive. (source: https://arxiv.org/abs/2612.48625v1)
  - 30 reported value (s) — Switching solvers costs 15-30 s per scene rebuild, making frequent work stealing expensive. (source: https://arxiv.org/abs/2612.48625v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: optimization, benchmark, fast
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: We measure seconds of validated trajectories committed to disk per GPU-hour.; Across rigid, soft-body, and cloth workloads on eight NVIDIA A800 GPUs, we find that tuned cloth simulation outpaces storage and that cloning parallel environments masks this bottleneck.; We present HetOpt, which combines per-solver data contracts and standalone verification with targeted solver optimizations, asynchronous persistence, and affinity-aware scheduling.; In 100-step cloth runs, HetOpt achieves 1.79x the durable throughput of a tuned native baseline (2.97x the default).; When demand shifts in a 180 s mixed workload, HetOpt improves durable throughput by 19.0% and the quota cycle rate by 10.5% over static proportional allocation.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
