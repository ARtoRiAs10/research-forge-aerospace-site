# Driving-LRM: 4D Large Reconstruction Model for Driving Scenes

- Paper: [2612.35513](https://arxiv.org/abs/2612.35513v1)
- Authors: Junge Zhang, Yanqi Jia, Runze Liao, Xiangbo Gao, Zhengzhong Tu, Jiachen Li
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #38 · Score: 0.2909
- Topics: UAV & Autonomy, Guidance, Navigation & Control, Aerodynamics & CFD

## Abstract

High-fidelity driving simulation is essential for advancing autonomous driving systems in perception, planning, and policy learning. As simulation becomes a scalable alternative to real-world data collection, photorealistic and spatio-temporally consistent rendering is critical for bridging the sim-to-real gap. However, achieving such realism is challenging due to complex motion dynamics, diverse scene appearances, and sparse sensor observations in real-world driving data. To address these, we propose Driving-LRM, a 4D large reconstruction model for driving scenes built around a Spatio-Temporal BEV decoder that lifts multi-view tokens into per-timestep voxel volumes and refines patch-centric queries with multi-scale temporal and frame-level spatial cross-attention. By leveraging feed-forward reconstruction, Driving-LRM converts real-world video sequences into reliable and temporally coherent 3D representations, providing a strong foundation for high-fidelity driving simulation and autonomous driving development. Project website: https://driving-lrm.github.io/

## Summary (pipeline, original wording)

- **Problem:** However, achieving such realism is challenging due to complex motion dynamics, diverse scene appearances, and sparse sensor observations in real-world driving data.
- **Method:** To address these, we propose Driving-LRM, a 4D large reconstruction model for driving scenes built around a Spatio-Temporal BEV decoder that lifts multi-view tokens into per-timestep voxel volumes and refines patch-centric queries with multi-scale temporal and frame-level spatial cross-attention.
- **Key result:** However, achieving such realism is challenging due to complex motion dynamics, diverse scene appearances, and sparse sensor observations in real-world driving data.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, achieving such realism is challenging due to complex motion dynamics, diverse scene appearances, and sparse sensor observations in real-world driving data.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.35513v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 2/5 — baseline: potential for adaptation is plausible but unverified
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: To address these, we propose Driving-LRM, a 4D large reconstruction model for driving scenes built around a Spatio-Temporal BEV decoder that lifts multi-view tokens into per-timestep voxel volumes and refines patch-centr; By leveraging feed-forward reconstruction, Driving-LRM converts real-world video sequences into reliable and temporally coherent 3D representations, providing a strong foundation for high-fidelity driving simulation and 
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
