# PolarFlow: World-Guided Reinforcement Learning via Attraction and Repulsion for One-Step Driving Policies

- Paper: [2612.50734](https://arxiv.org/abs/2612.50734v1)
- Authors: Yuhao Wei, Ze Xu, Delin Ouyang, Chen Yang, Rende Cheng, Yingchen Wang, Jie Li, Gang He, Zhanhua Zhang, Guofa Li
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #2 · Score: 0.3992
- Topics: UAV & Autonomy, Aerodynamics & CFD, Aeroacoustics, Guidance, Navigation & Control

## Abstract

World-action models (WAMs) leverage scenario prediction to provide flow-matching action experts with rich spatiotemporal priors for end-to-end autonomous driving. However, existing WAMs entangle scene conditioning and policy exploration with action-level noise and stochastic transitions, yielding redundant, noise-sensitive world features and limited, inefficient exploration for one-step planners. We train PolarFlow, a one-step planner, with world-guided RL that combines attraction and repulsion in control space. It aggregates multi-view dynamics into compact scene registers and injects these world representations into action generation via asymmetric joint attention and adaptive layer normalization. During training, ExploreNet queries the same registers to guide joint sampling of longitudinal acceleration and yaw rate sequences, generating a group of candidate trajectories per scene for RL. One-step reinforcement flow distillation maps signed advantages derived from intra-group reward differences to a single velocity target. This target jointly updates the world model and planner, steering the policy toward higher-reward maneuvers and away from lower-reward ones. Trained solely on NAVSIM, PolarFlow generates a single trajectory in one step, scoring 93.76 PDMS and 93.00 EPDMS on navtest. It also sets the state of the art in zero-shot planning on nuScenes and in closed-loop driving on HUGSIM and WorldEngine. Code is available at https://github.com/wyh-autonomy/PolarFlow.

## Summary (pipeline, original wording)

- **Problem:** However, existing WAMs entangle scene conditioning and policy exploration with action-level noise and stochastic transitions, yielding redundant, noise-sensitive world features and limited, inefficient exploration for one-step planners.
- **Method:** We train PolarFlow, a one-step planner, with world-guided RL that combines attraction and repulsion in control space.
- **Key result:** Trained solely on NAVSIM, PolarFlow generates a single trajectory in one step, scoring 93.76 PDMS and 93.00 EPDMS on navtest.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, existing WAMs entangle scene conditioning and policy exploration with action-level noise and stochastic transitions, yielding redundant, noise-sensitive world features and limited, inefficient exploration for one-step planners.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.50734v1
- **Key numbers:**
  - 93.76 reported value — Trained solely on NAVSIM, PolarFlow generates a single trajectory in one step, scoring 93.76 PDMS and 93.00 EPDMS on navtest. (source: https://arxiv.org/abs/2612.50734v1)
  - 93.0 reported value — Trained solely on NAVSIM, PolarFlow generates a single trajectory in one step, scoring 93.76 PDMS and 93.00 EPDMS on navtest. (source: https://arxiv.org/abs/2612.50734v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: efficient, control, prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: However, existing WAMs entangle scene conditioning and policy exploration with action-level noise and stochastic transitions, yielding redundant, noise-sensitive world features and limited, inefficient exploration for on; We train PolarFlow, a one-step planner, with world-guided RL that combines attraction and repulsion in control space.; One-step reinforcement flow distillation maps signed advantages derived from intra-group reward differences to a single velocity target.; Trained solely on NAVSIM, PolarFlow generates a single trajectory in one step, scoring 93.76 PDMS and 93.00 EPDMS on navtest.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
