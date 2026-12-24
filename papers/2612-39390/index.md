# SPM-Nav: Persistent Space--Portal Memory for Zero-Shot Object Navigation

- Paper: [2612.39390](https://arxiv.org/abs/2612.39390v1)
- Authors: Yi Liu, Hongda Zhang, Zhongxue Gan, Chun Ouyang
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #50 · Score: 0.2934
- Topics: Aerodynamics & CFD, Guidance, Navigation & Control, Hypersonics

## Abstract

Zero-shot object navigation requires long-horizon search in unseen environments, where effective decisions depend on both target likelihood and accumulated search history. However, existing spatial representations often leave search evidence and progress fragmented, limiting the persistence and reuse of search experience across revisits. To address this issue, SPM-Nav presents a zero-shot object navigation framework centered on Persistent Space-Portal Memory. Each Space maintains a persistent regional search state that consolidates regional semantics, target evidence, historical observations, negative evidence, and search progress across locations and viewpoints. Portals represent traversal-validated inter-Space transitions and preserve reusable connectivity between regions. Building upon this memory, Adaptive Space Search dynamically adjusts local search effort according to accumulated Space states, reducing redundant inspection while preserving essential inter-region connectivity. SPM-Nav is evaluated on HM3D-v1, HM3D-v2, and MP3D, achieving success rates of 70.6%, 83.8%, and 55.7%, respectively. Component ablations and mechanism analyses provide complementary evidence for the roles of persistent search states, reusable inter-Space transitions, and memory-conditioned adaptive allocation.

## Summary (pipeline, original wording)

- **Problem:** However, existing spatial representations often leave search evidence and progress fragmented, limiting the persistence and reuse of search experience across revisits.
- **Method:** However, existing spatial representations often leave search evidence and progress fragmented, limiting the persistence and reuse of search experience across revisits.
- **Key result:** SPM-Nav is evaluated on HM3D-v1, HM3D-v2, and MP3D, achieving success rates of 70.6%, 83.8%, and 55.7%, respectively.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, existing spatial representations often leave search evidence and progress fragmented, limiting the persistence and reuse of search experience across revisits.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.39390v1
- **Key numbers:**
  - 70.6 reported value (%) — SPM-Nav is evaluated on HM3D-v1, HM3D-v2, and MP3D, achieving success rates of 70.6%, 83.8%, and 55.7%, respectively. (source: https://arxiv.org/abs/2612.39390v1)
  - 83.8 reported value (%) — SPM-Nav is evaluated on HM3D-v1, HM3D-v2, and MP3D, achieving success rates of 70.6%, 83.8%, and 55.7%, respectively. (source: https://arxiv.org/abs/2612.39390v1)
  - 55.7 reported value (%) — SPM-Nav is evaluated on HM3D-v1, HM3D-v2, and MP3D, achieving success rates of 70.6%, 83.8%, and 55.7%, respectively. (source: https://arxiv.org/abs/2612.39390v1)

## Buildability

- Method family: kalman_navigation
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (kalman_navigation)
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (kalman_navigation)
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Zero-shot object navigation requires long-horizon search in unseen environments, where effective decisions depend on both target likelihood and accumulated search history.; However, existing spatial representations often leave search evidence and progress fragmented, limiting the persistence and reuse of search experience across revisits.; To address this issue, SPM-Nav presents a zero-shot object navigation framework centered on Persistent Space-Portal Memory.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template kalman_navigation
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
