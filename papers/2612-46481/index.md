# DistriMend: LLM Agents for Runtime Repair of Distributed Computing Services in Orbit

- Paper: [2612.46481](https://arxiv.org/abs/2612.46481v1)
- Authors: Pengcheng Luo, Zenghui Zhang, Genke Yang, Jian Chu
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #58 · Score: 0.3022
- Topics: Orbital Mechanics, Space Systems

## Abstract

Orbital computing clusters distribute compute stages and shared services across multiple satellites. A software fault can stall tasks on several spacecraft, and intermittent ground contact limits when the ground can obtain evidence and deliver repairs. Automated runtime repair for these services remains underexplored, particularly when diagnosis, action delivery, and verification must span intermittent contacts. We propose DistriMend, a ground-space repair framework that connects a large language model (LLM) agent on the ground to onboard executors through a shared maintenance interface. DistriMend organizes observations by task dependency so the agent can select repairs for delivery within the available contact time. Onboard executors apply received actions according to local state, and task progress guides follow-up repair, helping stalled pipelines resume execution. Across 54 configurations with 8 to 32 emulated satellites, DistriMend reduces mean cumulative service loss by 66.6% and mean time to stable recovery by 73.3% relative to RepairAgent, the strongest of nine baselines. It correctly recovers 53 configurations, compared with 39 for RepairAgent. These results show that DistriMend can improve the continuity of distributed computing services in orbit under intermittent ground contact.

## Summary (pipeline, original wording)

- **Problem:** Orbital computing clusters distribute compute stages and shared services across multiple satellites.
- **Method:** We propose DistriMend, a ground-space repair framework that connects a large language model (LLM) agent on the ground to onboard executors through a shared maintenance interface.
- **Key result:** Across 54 configurations with 8 to 32 emulated satellites, DistriMend reduces mean cumulative service loss by 66.6% and mean time to stable recovery by 73.3% relative to RepairAgent, the strongest of nine baselines.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Automated runtime repair for these services remains underexplored, particularly when diagnosis, action delivery, and verification must span intermittent contacts.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.46481v1
- **Key numbers:**
  - 54 reported value — Across 54 configurations with 8 to 32 emulated satellites, DistriMend reduces mean cumulative service loss by 66.6% and mean time to stable recovery by 73.3% relative to RepairAgent, the strongest of  (source: https://arxiv.org/abs/2612.46481v1)
  - 32 reported value — Across 54 configurations with 8 to 32 emulated satellites, DistriMend reduces mean cumulative service loss by 66.6% and mean time to stable recovery by 73.3% relative to RepairAgent, the strongest of  (source: https://arxiv.org/abs/2612.46481v1)
  - 66.6 reported value (%) — Across 54 configurations with 8 to 32 emulated satellites, DistriMend reduces mean cumulative service loss by 66.6% and mean time to stable recovery by 73.3% relative to RepairAgent, the strongest of  (source: https://arxiv.org/abs/2612.46481v1)
  - 73.3 reported value (%) — Across 54 configurations with 8 to 32 emulated satellites, DistriMend reduces mean cumulative service loss by 66.6% and mean time to stable recovery by 73.3% relative to RepairAgent, the strongest of  (source: https://arxiv.org/abs/2612.46481v1)
  - 53 reported value — It correctly recovers 53 configurations, compared with 39 for RepairAgent. (source: https://arxiv.org/abs/2612.46481v1)
  - 39 reported value — It correctly recovers 53 configurations, compared with 39 for RepairAgent. (source: https://arxiv.org/abs/2612.46481v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 2/5 — baseline: potential for adaptation is plausible but unverified
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We propose DistriMend, a ground-space repair framework that connects a large language model (LLM) agent on the ground to onboard executors through a shared maintenance interface.; DistriMend organizes observations by task dependency so the agent can select repairs for delivery within the available contact time.; Across 54 configurations with 8 to 32 emulated satellites, DistriMend reduces mean cumulative service loss by 66.6% and mean time to stable recovery by 73.3% relative to RepairAgent, the strongest of nine baselines.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
