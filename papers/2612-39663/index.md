# Screening Generator Exposure to Oscillating Data Center Loads: A Power Fluctuation Distribution Metric and Its Validity Limits

- Paper: [2612.39663](https://arxiv.org/abs/2612.39663v1)
- Authors: Shuchismita Biswas, Antos C. Varghese, Sameer Nekkalapu, Brett Ross
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #42 · Score: 0.3096
- Topics: Guidance, Navigation & Control, Aerodynamics & CFD, Structures & Composites

## Abstract

Cyclic loads from hyperscale data centers training large language models can excite torsional oscillations that accumulate fatigue on generator shafts. To take appropriate monitoring and mitigation actions, utilities need efficient methods to identify the units most exposed to load-induced power fluctuations. Screening metrics proposed in prior work (e.g., unit interaction factor and current-gain-based load sharing) were developed for closed-loop subsynchronous interactions or assume radial connections, and can underestimate the impact on generators in meshed networks. This paper proposes the power fluctuation distribution metric (PFDM), a closed-form estimate of the share of a load's active-power swing absorbed by synchronous generators in a meshed network. PFDM can be computed from a solved planning case using standard functions available in most commercial positive-sequence simulation platforms, which makes it practical for utility use. Validation against phasor-domain and EMT simulations on the IEEE 39-bus and WECC 240-bus systems shows that PFDM identifies generators most affected by oscillating data center loads and accurately predicts each unit's share of the power swing.

## Summary (pipeline, original wording)

- **Problem:** Cyclic loads from hyperscale data centers training large language models can excite torsional oscillations that accumulate fatigue on generator shafts.
- **Method:** This paper proposes the power fluctuation distribution metric (PFDM), a closed-form estimate of the share of a load's active-power swing absorbed by synchronous generators in a meshed network.
- **Key result:** Validation against phasor-domain and EMT simulations on the IEEE 39-bus and WECC 240-bus systems shows that PFDM identifies generators most affected by oscillating data center loads and accurately predicts each unit's share of the power swing.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Screening metrics proposed in prior work (e.g., unit interaction factor and current-gain-based load sharing) were developed for closed-loop subsynchronous interactions or assume radial connections, and can underestimate the impact on generators in meshed networks.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.39663v1
- **Key numbers:**
  - 39 reported value — Validation against phasor-domain and EMT simulations on the IEEE 39-bus and WECC 240-bus systems shows that PFDM identifies generators most affected by oscillating data center loads and accurately pre (source: https://arxiv.org/abs/2612.39663v1)
  - 240 reported value — Validation against phasor-domain and EMT simulations on the IEEE 39-bus and WECC 240-bus systems shows that PFDM identifies generators most affected by oscillating data center loads and accurately pre (source: https://arxiv.org/abs/2612.39663v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: efficient, practical
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: This paper proposes the power fluctuation distribution metric (PFDM), a closed-form estimate of the share of a load's active-power swing absorbed by synchronous generators in a meshed network.; Validation against phasor-domain and EMT simulations on the IEEE 39-bus and WECC 240-bus systems shows that PFDM identifies generators most affected by oscillating data center loads and accurately predicts each unit's sh
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
