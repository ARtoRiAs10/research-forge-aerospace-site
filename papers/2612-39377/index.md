# Physics-Guided Wind Power Forecasting With Causal State Reconstruction Under Structured SCADA Outages

- Paper: [2612.39377](https://arxiv.org/abs/2612.39377v1)
- Authors: Md Rezwan Parvez, Hamed Moayyed, Ahmed Abdelaziz Elsayed, Hussein Abdeltawab
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #46 · Score: 0.2958
- Topics: Guidance, Navigation & Control, Aeroacoustics, Structures & Composites

## Abstract

Prolonged outages in supervisory control and data acquisition (SCADA) streams remove the recent turbine-level observations required by data-driven wind power forecasters and limit the effectiveness of conventional imputation during extended data gaps. This paper proposes a physics-guided framework that exploits spatial information to compensate for missing temporal observations. Because inter-turbine wake interactions persist despite missing measurements, a differentiable Jensen-Park wake operator uses available observations to generate direction dependent, causal power estimates. Since these estimates are approximate, a physics-guided Kalman filter combines them with temporal predictions and available measurements through uncertainty-weighted updates to reconstruct missing power states and reduce measurement-noise effects. As reconstruction quality varies with gap duration and wake conditions, an adaptive reliability gate combines reconstructed and causally forward filled inputs to limit reliance on uncertain estimates and outdated observations. To capture inter-turbine dependencies beyond those represented by wake physics, a dual physical-data-driven graph combines wake interactions with learned spatial relationships. To account for variations in input confidence over time, a reliability weighted causal temporal encoder reduces the influence of low confidence time steps on multi-horizon forecasts. Evaluation on 18 months of operational data from a 42-turbine farm under random, block, and whole-turbine outages with missingness rates up to 80% demonstrates consistent reductions in forecasting error relative to the strongest imputation-based benchmark under structured outages across all evaluated horizons.

## Summary (pipeline, original wording)

- **Problem:** Prolonged outages in supervisory control and data acquisition (SCADA) streams remove the recent turbine-level observations required by data-driven wind power forecasters and limit the effectiveness of conventional imputation during extended data gaps.
- **Method:** This paper proposes a physics-guided framework that exploits spatial information to compensate for missing temporal observations.
- **Key result:** Since these estimates are approximate, a physics-guided Kalman filter combines them with temporal predictions and available measurements through uncertainty-weighted updates to reconstruct missing power states and reduce measurement-noise effects.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.39377v1
- **Key numbers:**
  - 18 reported value — Evaluation on 18 months of operational data from a 42-turbine farm under random, block, and whole-turbine outages with missingness rates up to 80% demonstrates consistent reductions in forecasting err (source: https://arxiv.org/abs/2612.39377v1)
  - 42 reported value — Evaluation on 18 months of operational data from a 42-turbine farm under random, block, and whole-turbine outages with missingness rates up to 80% demonstrates consistent reductions in forecasting err (source: https://arxiv.org/abs/2612.39377v1)
  - 80 reported value (%) — Evaluation on 18 months of operational data from a 42-turbine farm under random, block, and whole-turbine outages with missingness rates up to 80% demonstrates consistent reductions in forecasting err (source: https://arxiv.org/abs/2612.39377v1)

## Buildability

- Method family: kalman_navigation
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (kalman_navigation)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (kalman_navigation); +1: practical cues: control, benchmark, prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Prolonged outages in supervisory control and data acquisition (SCADA) streams remove the recent turbine-level observations required by data-driven wind power forecasters and limit the effectiveness of conventional imputa; To capture inter-turbine dependencies beyond those represented by wake physics, a dual physical-data-driven graph combines wake interactions with learned spatial relationships.; To account for variations in input confidence over time, a reliability weighted causal temporal encoder reduces the influence of low confidence time steps on multi-horizon forecasts.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template kalman_navigation
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
