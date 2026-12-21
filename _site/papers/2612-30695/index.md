# DS-GRPO: Noise-Space Adaptation of Diffusion Policies with Action-Space Verification

- Paper: [2612.30695](https://arxiv.org/abs/2612.30695v1)
- Authors: Siqiao Huang, Qingxin Wang, Wentao Zhang, Guanqi He, Guanchen Chu, Yulin Zhang, Hang Zhao
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #49 · Score: 0.2703
- Topics: Aerodynamics & CFD, Aeroacoustics, Guidance, Navigation & Control

## Abstract

Diffusion steering adapts a pretrained generative policy without altering its weights: a small steering policy selects the initial noise of the frozen sampler, reweighting the base policy's behaviors within their support. Yet the signals one could adapt to, e.g., a demonstration, a success, a distance to a target, are all only verifiable in action space, while steering optimizes in noise space. Existing methods resolve this mismatch with different trade-offs. Critic-based noise-space RL verifies in action space but pays the cost of exploration and value estimation through environment transitions. Inversion-based steering instead maps demonstrated actions back to noise space, regressing on noise labels rather than minimizing action-space distance. We propose DS-GRPO, combining the benefits of both supervision from demonstrations and direct verification in action space. At each observation, it draws a group of noise samples from the steering policy, decodes them through the frozen sampler, and scores the resulting actions against the demonstration. These scores guide steering-policy updates through group-relative policy gradients. Across simulation and real-world experiments including offline behavior cloning, goal-conditioned behavior cloning, and online DAgger, DS-GRPO matches or outperforms pre-existing steering methods on most tasks, providing a concrete step towards efficient yet effective policy adaptation.

## Summary (pipeline, original wording)

- **Problem:** Diffusion steering adapts a pretrained generative policy without altering its weights: a small steering policy selects the initial noise of the frozen sampler, reweighting the base policy's behaviors within their support.
- **Method:** We propose DS-GRPO, combining the benefits of both supervision from demonstrations and direct verification in action space.
- **Key result:** Across simulation and real-world experiments including offline behavior cloning, goal-conditioned behavior cloning, and online DAgger, DS-GRPO matches or outperforms pre-existing steering methods on most tasks, providing a concrete step towards efficient yet effective policy adaptation.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.30695v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: efficient
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We propose DS-GRPO, combining the benefits of both supervision from demonstrations and direct verification in action space.; Across simulation and real-world experiments including offline behavior cloning, goal-conditioned behavior cloning, and online DAgger, DS-GRPO matches or outperforms pre-existing steering methods on most tasks, providing
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
