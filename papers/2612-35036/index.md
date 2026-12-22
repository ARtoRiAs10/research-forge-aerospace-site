# Eigenstate-Aligned Constraint-Typed Quantum Mixers for Hardware-Aware Constrained Optimization

- Paper: [2612.35036](https://arxiv.org/abs/2612.35036v1)
- Authors: Chia-Ho Ou
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #28 · Score: 0.2879
- Topics: Guidance, Navigation & Control, Aerodynamics & CFD

## Abstract

A two-qubit mixer can preserve the span of three allowed labels yet disturb the prepared state when the cost phase is zero. Eigenstate-aligned constraint-typed (EACT) compilation selects transitions from local feasibility tables and adjusts the relative phases of active and idle labels. For fixed rotation axes, an exact expression relates control-phase errors to echo return. When the phase of the fourth label is free, the pattern of nonzero entries in the three-label unitary determines whether zero, one or two controlled-Z gates are necessary. The classification also identifies all phases that attain the minimum. The ordered EACT mixer requires exactly two such gates whenever both transitions transfer amplitude. For uniform preparation, one gate per transition suffices because the two sign changes on the unused label cancel. On three superconducting processors, mean echo return over six nonzero angles was 0.933 for EACT and 0.264 for a control with different axes and phases. Across 36 configurations of 156-variable problems, joint synthesis used 2,060 controlled-Z gates compared with 2,504 for conventional separate rotations. In 27 configurations, the best feasible sample from the jointly synthesized circuit violated a restriction imposed by compilation. At matched entangling gate count and depth, the mean best normalized gap in 4,096 shots was 0.383 for this circuit and 0.444 for its zero-cost-angle control. Enforcing the compiled restrictions changed the mean gap difference from -0.061 to -0.039. The 95% paired interval for the change was [-0.024,0.068].

## Summary (pipeline, original wording)

- **Problem:** Across 36 configurations of 156-variable problems, joint synthesis used 2,060 controlled-Z gates compared with 2,504 for conventional separate rotations.
- **Method:** Eigenstate-aligned constraint-typed (EACT) compilation selects transitions from local feasibility tables and adjusts the relative phases of active and idle labels.
- **Key result:** On three superconducting processors, mean echo return over six nonzero angles was 0.933 for EACT and 0.264 for a control with different axes and phases.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.35036v1
- **Key numbers:**
  - 0.933 reported value — On three superconducting processors, mean echo return over six nonzero angles was 0.933 for EACT and 0.264 for a control with different axes and phases. (source: https://arxiv.org/abs/2612.35036v1)
  - 0.264 reported value — On three superconducting processors, mean echo return over six nonzero angles was 0.933 for EACT and 0.264 for a control with different axes and phases. (source: https://arxiv.org/abs/2612.35036v1)
  - 36 reported value — Across 36 configurations of 156-variable problems, joint synthesis used 2,060 controlled-Z gates compared with 2,504 for conventional separate rotations. (source: https://arxiv.org/abs/2612.35036v1)
  - 156 reported value — Across 36 configurations of 156-variable problems, joint synthesis used 2,060 controlled-Z gates compared with 2,504 for conventional separate rotations. (source: https://arxiv.org/abs/2612.35036v1)
  - 060 reported value — Across 36 configurations of 156-variable problems, joint synthesis used 2,060 controlled-Z gates compared with 2,504 for conventional separate rotations. (source: https://arxiv.org/abs/2612.35036v1)
  - 504 reported value — Across 36 configurations of 156-variable problems, joint synthesis used 2,060 controlled-Z gates compared with 2,504 for conventional separate rotations. (source: https://arxiv.org/abs/2612.35036v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: control, optimization
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: In 27 configurations, the best feasible sample from the jointly synthesized circuit violated a restriction imposed by compilation.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
