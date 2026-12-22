# CoLM: Controllable Generation for Text-Driven Humanoid Loco-Manipulation

- Paper: [2612.35354](https://arxiv.org/abs/2612.35354v1)
- Authors: Han Jiang, Siheng Zhao, Ting-Hsuan Chen, Yue Wang
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #53 · Score: 0.2816
- Topics: Guidance, Navigation & Control

## Abstract

Humanoid loco-manipulation requires coordinated whole-body motion that is semantically aligned, contact-consistent, spatially controllable, and physically executable. However, collecting such motion data through teleoperation or motion capture is costly, while existing generative approaches do not model or control the manipulated object. To this end, we present CoLM, a framework for generating and executing humanoid loco-manipulation from language and explicit object-level spatial constraints. Given a text description, object geometry, and the initial humanoid and object states, CoLM jointly generates humanoid and object motion while supporting spatial control ranging from a target object pose to a full trajectory. To provide training data at scale, we construct a humanoid loco-manipulation dataset by retargeting existing human-object interaction data to humanoid with contact-guided refinement. We further introduce the interaction field, a dense representation of humanoid-object spatial relations that serves as a shared interaction objective across generation and execution. Experiments show that CoLM outperforms existing baselines in motion quality, semantic fidelity, contact preservation, and dynamic executability, while satisfying specified object-level spatial constraints without sacrificing contact quality. We further demonstrate the real-world applicability of CoLM through successful execution of diverse loco-manipulation tasks on a Unitree G1 humanoid. Additional results are available at https://colm-humanoid.github.io/

## Summary (pipeline, original wording)

- **Problem:** However, collecting such motion data through teleoperation or motion capture is costly, while existing generative approaches do not model or control the manipulated object.
- **Method:** To this end, we present CoLM, a framework for generating and executing humanoid loco-manipulation from language and explicit object-level spatial constraints.
- **Key result:** Experiments show that CoLM outperforms existing baselines in motion quality, semantic fidelity, contact preservation, and dynamic executability, while satisfying specified object-level spatial constraints without sacrificing contact quality.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, collecting such motion data through teleoperation or motion capture is costly, while existing generative approaches do not model or control the manipulated object.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.35354v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: control
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: To this end, we present CoLM, a framework for generating and executing humanoid loco-manipulation from language and explicit object-level spatial constraints.; To provide training data at scale, we construct a humanoid loco-manipulation dataset by retargeting existing human-object interaction data to humanoid with contact-guided refinement.; We further introduce the interaction field, a dense representation of humanoid-object spatial relations that serves as a shared interaction objective across generation and execution.; We further demonstrate the real-world applicability of CoLM through successful execution of diverse loco-manipulation tasks on a Unitree G1 humanoid.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
