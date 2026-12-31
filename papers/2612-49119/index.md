# GraphSim: A Library for GNN-based Rigid-Body Physics Prediction

- Paper: [2612.49119](https://arxiv.org/abs/2612.49119v1)
- Authors: Zongyao Yi, Joachim Hertzberg, Martin Atzmueller
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #26 · Score: 0.3458
- Topics: Guidance, Navigation & Control, ML for Flight Dynamics

## Abstract

Graph neural network (GNN) simulators predict the motion of rigid objects in contact by encoding a scene as a graph of interacting mesh or object nodes and processing it with message passing. This encode-process-decode pipeline is shared by several published methods, but only as separate codebases, if publicly available at all, which makes them hard to compare and benchmark. We present GraphSim, a PyTorch library in which these GNN models share one common pipeline with interchangeable graph building methods and decoding specifications. The models can therefore be directly compared and serve as baselines for new methods. Furthermore, the pipeline is designed for batched simulation in practical robotics use cases, such as sampling-based MPC and filtering. GraphSim currently supports two types of scenarios: colliding rigid objects under gravity and robotic contact-rich manipulation. For the rigid-fall scenario, we adapt the Kubric MOVi dataset generator for training and develop a physical plausibility probe suite for evaluation, extending the evaluation metrics beyond trajectory-level accuracy. To demonstrate its application on robotic manipulation, GraphSim integrates the simulation pipeline with an MPC agent and a particle filter for control and state estimation in a peg insertion task. Code and datasets are publicly available as open source.

## Summary (pipeline, original wording)

- **Problem:** Graph neural network (GNN) simulators predict the motion of rigid objects in contact by encoding a scene as a graph of interacting mesh or object nodes and processing it with message passing.
- **Method:** We present GraphSim, a PyTorch library in which these GNN models share one common pipeline with interchangeable graph building methods and decoding specifications.
- **Key result:** Code and datasets are publicly available as open source.
- **Claimed novelty:** The models can therefore be directly compared and serve as baselines for new methods.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MOVi
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.49119v1

## Buildability

- Method family: kalman_navigation
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (kalman_navigation); +1: no reported numeric results in the abstract
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: aligned with a practical prototype template (kalman_navigation); +1: practical cues: design, control, benchmark
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Graph neural network (GNN) simulators predict the motion of rigid objects in contact by encoding a scene as a graph of interacting mesh or object nodes and processing it with message passing.; This encode-process-decode pipeline is shared by several published methods, but only as separate codebases, if publicly available at all, which makes them hard to compare and benchmark.; We present GraphSim, a PyTorch library in which these GNN models share one common pipeline with interchangeable graph building methods and decoding specifications.; For the rigid-fall scenario, we adapt the Kubric MOVi dataset generator for training and develop a physical plausibility probe suite for evaluation, extending the evaluation metrics beyond trajectory-level accuracy.
- Inputs: paper abstract and metadata; dataset: MOVi; toy/synthetic inputs per template kalman_navigation
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
