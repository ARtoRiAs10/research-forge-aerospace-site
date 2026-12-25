# Distributed sequential simulation-based inference for massive black hole binaries

- Paper: [2612.37416](https://arxiv.org/abs/2612.37416v1)
- Authors: Huifang Lyu, James Alvey, Philippa S. Cole, Valerie Domcke, Paraskevas Lampropoulos, Mauro Pieroni, Christoph Weniger
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #13 · Score: 0.3797
- Topics: Guidance, Navigation & Control, Aerodynamics & CFD

## Abstract

Massive black hole binaries (MBHBs) are one of the key target sources for the Laser Interferometer Space Antenna (LISA). The main data analysis challenge for this source class resides in the very large prior-to-posterior volume ratio that comes with the accurate determination of the parameters of these loud sources. In this work, we present LISA-Falcon for MBHBs, a distributed simulation-based inference (SBI) pipeline for MBHB parameter estimation based on truncated sequential flow-matching posterior estimation. Singular value decomposition and feature-based tokenisation compress the input data, whilst round-based simulations from proposal regions that can both contract and expand between rounds allow for robust zooming-in on the posterior region. The resulting posteriors are accurate, as confirmed by high importance-sampling efficiencies, close agreement with nested sampling, and rank-based coverage tests, both on a specific MBHB event in LDC1-1 (Radler) and 100 random injections. Because our pipeline is distributed by construction, it immediately extends to the joint inference of two and three MBHBs whose signals overlap. We use this to demonstrate the scalability of the method, and show, for example, that the required number of simulations grows only moderately with the number of sources.

## Summary (pipeline, original wording)

- **Problem:** The main data analysis challenge for this source class resides in the very large prior-to-posterior volume ratio that comes with the accurate determination of the parameters of these loud sources.
- **Method:** In this work, we present LISA-Falcon for MBHBs, a distributed simulation-based inference (SBI) pipeline for MBHB parameter estimation based on truncated sequential flow-matching posterior estimation.
- **Key result:** The resulting posteriors are accurate, as confirmed by high importance-sampling efficiencies, close agreement with nested sampling, and rank-based coverage tests, both on a specific MBHB event in LDC1-1 (Radler) and 100 random injections.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.37416v1
- **Key numbers:**
  - 100 reported value — The resulting posteriors are accurate, as confirmed by high importance-sampling efficiencies, close agreement with nested sampling, and rank-based coverage tests, both on a specific MBHB event in LDC1 (source: https://arxiv.org/abs/2612.37416v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: In this work, we present LISA-Falcon for MBHBs, a distributed simulation-based inference (SBI) pipeline for MBHB parameter estimation based on truncated sequential flow-matching posterior estimation.; The resulting posteriors are accurate, as confirmed by high importance-sampling efficiencies, close agreement with nested sampling, and rank-based coverage tests, both on a specific MBHB event in LDC1-1 (Radler) and 100 ; Because our pipeline is distributed by construction, it immediately extends to the joint inference of two and three MBHBs whose signals overlap.; We use this to demonstrate the scalability of the method, and show, for example, that the required number of simulations grows only moderately with the number of sources.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
