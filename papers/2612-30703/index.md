# MiND-SLAM: A Microcontroller-deployable Neural Dense SLAM

- Paper: [2612.30703](https://arxiv.org/abs/2612.30703v1)
- Authors: Luca Crupi, Lorenzo Lamberti, Alessandro Giusti, Daniele Palossi
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #33 · Score: 0.2777
- Topics: Guidance, Navigation & Control, Aerodynamics & CFD

## Abstract

We present MiND-SLAM, the first neural dense SLAM system that runs entirely on an ultra-low-power microcontroller unit (MCU): a device 3-4 orders of magnitude less capable than the GPUs required for existing approaches. Neural SLAM algorithms track camera poses and learn a signed distance function to encode the map implicitly in the network parameters, requiring up to several GB of memory. MiND-SLAM builds upon the state-of-the-art Co-SLAM and redefines it with several key contributions, from efficient keyframe selection and pixel sampling to backpropagation-free pose refinement and quantization-aware learning. Compared to Co-SLAM and tested on TUM RGB-D, Replica, and Synthetic datasets, our work achieves a massive reduction in the memory footprint (up to 437$\times$ less) and in computation (up to 417$\times$ fewer Ops/frame) with a small increase in trajectory error (worst case: from 0.9 to 2.2 cm on Replica) and map error (worst case: from 2.7 to 4.6 cm on Synthetic). Finally, deployed on a GWT GAP9 MCU, MiND-SLAM runs at 1.9 frame/s within only 56 mW, i.e., 5700$\times$ smaller power envelope than an NVIDIA RTX4080 GPU (at peak), opening unprecedented research directions in resource-constrained robotics and battery-powered embedded systems.

## Summary (pipeline, original wording)

- **Problem:** We present MiND-SLAM, the first neural dense SLAM system that runs entirely on an ultra-low-power microcontroller unit (MCU): a device 3-4 orders of magnitude less capable than the GPUs required for existing approaches.
- **Method:** We present MiND-SLAM, the first neural dense SLAM system that runs entirely on an ultra-low-power microcontroller unit (MCU): a device 3-4 orders of magnitude less capable than the GPUs required for existing approaches.
- **Key result:** We present MiND-SLAM, the first neural dense SLAM system that runs entirely on an ultra-low-power microcontroller unit (MCU): a device 3-4 orders of magnitude less capable than the GPUs required for existing approaches.
- **Claimed novelty:** We present MiND-SLAM, the first neural dense SLAM system that runs entirely on an ultra-low-power microcontroller unit (MCU): a device 3-4 orders of magnitude less capable than the GPUs required for existing approaches.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $\times$; $\times$; $\times$
- **Source:** https://arxiv.org/abs/2612.30703v1
- **Key numbers:**
  - 437 reported value — Compared to Co-SLAM and tested on TUM RGB-D, Replica, and Synthetic datasets, our work achieves a massive reduction in the memory footprint (up to 437$\times$ less) and in computation (up to 417$\time (source: https://arxiv.org/abs/2612.30703v1)
  - 417 reported value — Compared to Co-SLAM and tested on TUM RGB-D, Replica, and Synthetic datasets, our work achieves a massive reduction in the memory footprint (up to 437$\times$ less) and in computation (up to 417$\time (source: https://arxiv.org/abs/2612.30703v1)
  - 0.9 reported value — Compared to Co-SLAM and tested on TUM RGB-D, Replica, and Synthetic datasets, our work achieves a massive reduction in the memory footprint (up to 437$\times$ less) and in computation (up to 417$\time (source: https://arxiv.org/abs/2612.30703v1)
  - 2.2 reported value — Compared to Co-SLAM and tested on TUM RGB-D, Replica, and Synthetic datasets, our work achieves a massive reduction in the memory footprint (up to 437$\times$ less) and in computation (up to 417$\time (source: https://arxiv.org/abs/2612.30703v1)
  - 2.7 reported value — Compared to Co-SLAM and tested on TUM RGB-D, Replica, and Synthetic datasets, our work achieves a massive reduction in the memory footprint (up to 437$\times$ less) and in computation (up to 417$\time (source: https://arxiv.org/abs/2612.30703v1)
  - 4.6 reported value — Compared to Co-SLAM and tested on TUM RGB-D, Replica, and Synthetic datasets, our work achieves a massive reduction in the memory footprint (up to 437$\times$ less) and in computation (up to 417$\time (source: https://arxiv.org/abs/2612.30703v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: efficient, control, deploy
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: We present MiND-SLAM, the first neural dense SLAM system that runs entirely on an ultra-low-power microcontroller unit (MCU): a device 3-4 orders of magnitude less capable than the GPUs required for existing approaches.; Finally, deployed on a GWT GAP9 MCU, MiND-SLAM runs at 1.9 frame/s within only 56 mW, i.e., 5700$\times$ smaller power envelope than an NVIDIA RTX4080 GPU (at peak), opening unprecedented research directions in resource-
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
