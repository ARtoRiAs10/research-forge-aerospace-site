# STORM: Semantic Topological Object Retrieval and Mapping using Vision-Language Models

- Paper: [2612.35226](https://arxiv.org/abs/2612.35226v1)
- Authors: Iván del Pino, Anaís Garrell, Alberto Sanfeliu
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #21 · Score: 0.2928
- Topics: Guidance, Navigation & Control, Aeroacoustics, Aerodynamics & CFD, Orbital Mechanics

## Abstract

Open-vocabulary 3D scene graphs enable rich semantic querying, yet while they excel in simulation, they remain fragile in physical deployments. Dense geometric-semantic fusion tightly couples open-set features with metric geometry, leaving representations vulnerable to real-world localization noise, depth artifacts, and segmentation errors. These unmodeled perturbations trigger cascading metric failures, such as depth smearing and entity duplications, compromising map reliability under non-ideal conditions. To address these limitations, we present Semantic Topological Object Retrieval and Mapping (STORM), a novel viewpoint-centric paradigm that shifts focus from noise-sensitive 3D object reconstructions to a decoupled, topological memory anchored to observation poses. STORM organizes spatial knowledge into a hierarchical scene graph, enabling fine-grained disambiguation of similar objects through surrounding context and spatial relationships. Given an open-vocabulary query, an embedding-driven Retrieval-Augmented Generation (RAG) engine with adaptive query expansion resolves spatial intent into a navigation waypoint. Upon arrival, an in-situ VLM re-detection loop locks onto the target instance to establish a reliable staging pose for downstream controllers. Across real-world evaluations (spanning six VLM backbones) and the ScanNet benchmark, STORM substantially outperforms dense geometric-semantic baselines in mapping fidelity and Object Density Ratio (ODR) while constructing spatial graphs an order of magnitude faster. Furthermore, under severe viewpoint perturbations, camera orientation offsets, and terminal positioning tolerances, our framework maintains remarkably robust visual re-detection, demonstrating high operational resilience for embodied AI and mobile robotics.

## Summary (pipeline, original wording)

- **Problem:** Open-vocabulary 3D scene graphs enable rich semantic querying, yet while they excel in simulation, they remain fragile in physical deployments.
- **Method:** To address these limitations, we present Semantic Topological Object Retrieval and Mapping (STORM), a novel viewpoint-centric paradigm that shifts focus from noise-sensitive 3D object reconstructions to a decoupled, topological memory anchored to observation poses.
- **Key result:** Open-vocabulary 3D scene graphs enable rich semantic querying, yet while they excel in simulation, they remain fragile in physical deployments.
- **Claimed novelty:** To address these limitations, we present Semantic Topological Object Retrieval and Mapping (STORM), a novel viewpoint-centric paradigm that shifts focus from noise-sensitive 3D object reconstructions to a decoupled, topological memory anchored to observation poses.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Open-vocabulary 3D scene graphs enable rich semantic querying, yet while they excel in simulation, they remain fragile in physical deployments.; These unmodeled perturbations trigger cascading metric failures, such as depth smearing and entity duplications, compromising map reliability under non-ideal conditions.; To address these limitations, we present Semantic Topological Object Retrieval and Mapping (STORM), a novel viewpoint-centric paradigm that shifts focus from noise-sensitive 3D object reconstructions to a decoupled, topological memory anchored to observation poses.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.35226v1

## Buildability

- Method family: kalman_navigation
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (kalman_navigation); +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (kalman_navigation); +1: practical cues: control, benchmark, deploy
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: To address these limitations, we present Semantic Topological Object Retrieval and Mapping (STORM), a novel viewpoint-centric paradigm that shifts focus from noise-sensitive 3D object reconstructions to a decoupled, topo
- Inputs: paper abstract and metadata; toy/synthetic inputs per template kalman_navigation
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
