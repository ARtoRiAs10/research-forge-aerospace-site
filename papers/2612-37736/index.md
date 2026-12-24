# Close encounters: decentralized multi-agent policy learning for contact-rich embodied interaction

- Paper: [2612.37736](https://arxiv.org/abs/2612.37736v1)
- Authors: Robin Courant, Vicky Kalogeiton, Iasonas Kokkinos
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #57 · Score: 0.2921
- Topics: UAV & Autonomy, ML for Flight Dynamics, Guidance, Navigation & Control, Aerodynamics & CFD

## Abstract

Contact-rich interaction is central to physical assistance and close cooperation, yet poses a challenging coordination problem: agents must make intentional contact, avoid interpenetration, and continually adapt to one another while using only partial, egocentric observations. We formulate this problem as a decentralized multi-agent control task involving two virtual human agents. Each agent has access to partial egocentric observations and fine-grained contact goals specified by body-surface marker pairs. Collaboration emerges through online multi-agent reinforcement learning (MARL) of a single policy that serves both agents across all tasks. We learn this coordination without captured two-person interaction data by introducing a shared latent action space for planning and control. Both agents operate in this space, which is learned from single-human motion data. The same representation enables us to generate synthetic interaction demonstrations through centralized trajectory optimization in the joint latent action space of the two agents, and use these demonstrations to bootstrap online RL. Across nine tasks with variation in body shape and initial pose, this combination increases success over online RL from 40% to 82% on two-contact tasks and from 20% to 69% on four-contact tasks.

## Summary (pipeline, original wording)

- **Problem:** Contact-rich interaction is central to physical assistance and close cooperation, yet poses a challenging coordination problem: agents must make intentional contact, avoid interpenetration, and continually adapt to one another while using only partial, egocentric observations.
- **Method:** We formulate this problem as a decentralized multi-agent control task involving two virtual human agents.
- **Key result:** Across nine tasks with variation in body shape and initial pose, this combination increases success over online RL from 40% to 82% on two-contact tasks and from 20% to 69% on four-contact tasks.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.37736v1
- **Key numbers:**
  - 40 reported value (%) — Across nine tasks with variation in body shape and initial pose, this combination increases success over online RL from 40% to 82% on two-contact tasks and from 20% to 69% on four-contact tasks. (source: https://arxiv.org/abs/2612.37736v1)
  - 82 reported value (%) — Across nine tasks with variation in body shape and initial pose, this combination increases success over online RL from 40% to 82% on two-contact tasks and from 20% to 69% on four-contact tasks. (source: https://arxiv.org/abs/2612.37736v1)
  - 20 reported value (%) — Across nine tasks with variation in body shape and initial pose, this combination increases success over online RL from 40% to 82% on two-contact tasks and from 20% to 69% on four-contact tasks. (source: https://arxiv.org/abs/2612.37736v1)
  - 69 reported value (%) — Across nine tasks with variation in body shape and initial pose, this combination increases success over online RL from 40% to 82% on two-contact tasks and from 20% to 69% on four-contact tasks. (source: https://arxiv.org/abs/2612.37736v1)

## Buildability

- Method family: trajectory_optimizer
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (trajectory_optimizer)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (trajectory_optimizer); +1: practical cues: control, optimization
- Compute: CPU sufficient for the prototype; original may use larger numerical studies.
- Algorithm steps: We formulate this problem as a decentralized multi-agent control task involving two virtual human agents.; Each agent has access to partial egocentric observations and fine-grained contact goals specified by body-surface marker pairs.; We learn this coordination without captured two-person interaction data by introducing a shared latent action space for planning and control.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template trajectory_optimizer
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
