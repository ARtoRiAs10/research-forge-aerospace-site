# YanLing: Contact-Centric Humanoid Skill Learning from Language and Human Demonstrations

- Paper: [2612.41243](https://arxiv.org/abs/2612.41243v1)
- Authors: Minghua Liu, Bingqing Zhao, Han Yu, Yuchen Huang, Yifan Wang, LingTak Chung, Jintao Xu, Xinzhou Wang
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #14 · Score: 0.3702
- Topics: Guidance, Navigation & Control, Aerodynamics & CFD

## Abstract

YanLing turns language requests and human demonstrations into whole-body humanoid skills. It represents each interaction through contacts between the robot and moving surfaces. These contacts guide dexterous retargeting, let a single demonstration support multiple approaches and layouts, and provide targets for object-conditioned control. Across 47 object types in GRAB, YanLing completes 84.5% of guided tabletop replays (153 of 181). On 400 layout requests, contact-aware search and trajectory refinement produce 325 motor demonstrations that pass independent free-base replay, 6.5 times the yield of direct command transfer. In 204 paired trials with a pedal bin displaced by 4 cm, the controller opens the lid beyond one radian in 98.0% of trials with object feedback and 21.6% without it. On a physical Unitree G1, we demonstrate coordinated reaching, grasping and stepping in refrigerator opening, can retrieval and paper disposal.

## Summary (pipeline, original wording)

- **Problem:** YanLing turns language requests and human demonstrations into whole-body humanoid skills.
- **Method:** It represents each interaction through contacts between the robot and moving surfaces.
- **Key result:** Across 47 object types in GRAB, YanLing completes 84.5% of guided tabletop replays (153 of 181).
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.41243v1
- **Key numbers:**
  - 47 reported value — Across 47 object types in GRAB, YanLing completes 84.5% of guided tabletop replays (153 of 181). (source: https://arxiv.org/abs/2612.41243v1)
  - 84.5 reported value (%) — Across 47 object types in GRAB, YanLing completes 84.5% of guided tabletop replays (153 of 181). (source: https://arxiv.org/abs/2612.41243v1)
  - 153 reported value — Across 47 object types in GRAB, YanLing completes 84.5% of guided tabletop replays (153 of 181). (source: https://arxiv.org/abs/2612.41243v1)
  - 181 reported value — Across 47 object types in GRAB, YanLing completes 84.5% of guided tabletop replays (153 of 181). (source: https://arxiv.org/abs/2612.41243v1)
  - 400 reported value — On 400 layout requests, contact-aware search and trajectory refinement produce 325 motor demonstrations that pass independent free-base replay, 6.5 times the yield of direct command transfer. (source: https://arxiv.org/abs/2612.41243v1)
  - 325 reported value — On 400 layout requests, contact-aware search and trajectory refinement produce 325 motor demonstrations that pass independent free-base replay, 6.5 times the yield of direct command transfer. (source: https://arxiv.org/abs/2612.41243v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: control
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: In 204 paired trials with a pedal bin displaced by 4 cm, the controller opens the lid beyond one radian in 98.0% of trials with object feedback and 21.6% without it.; On a physical Unitree G1, we demonstrate coordinated reaching, grasping and stepping in refrigerator opening, can retrieval and paper disposal.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
