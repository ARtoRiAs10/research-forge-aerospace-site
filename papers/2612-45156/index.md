# The Mathematics of Secret Santa: Fairness and Repeat Risk in Constrained Gift Exchanges

- Paper: [2612.45156](https://arxiv.org/abs/2612.45156v1)
- Authors: Aled Williams
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #34 · Score: 0.3168
- Topics: Aerodynamics & CFD

## Abstract

Six friends organise a Secret Santa exchange over two Christmases. Two procedures give the same distribution over complete assignments in each year. Under the first, if anyone draws the same name twice, three friends do so. Under the second, at most one friend repeats. The probability of any repeat doubles from 1/3 to 2/3, yet the expected number of repeats falls from one to 2/3. We minimise the expected number of repeats subject to a bound on the probability of any repeat. We also impose a common lower bound on the annual probability of each of the s donor--recipient pairs that occur in at least one feasible assignment. For fixed participants and eligibility, with the years interchangeable, we give an exact linear programme with 3s+1 variables and show how to generate a schedule from its solution. For five people over three years, with only self-gifts excluded, a formulation assigning probabilities to schedules requires 15,180 variables even after grouping schedules that differ only in year order. The compact formulation requires 61. We characterise the annual pair probabilities attainable without repeats. For a family of exchanges we derive the exact trade-off between repeat probability and expected count while keeping all annual pair probabilities fixed. If eligibility varies by year, deciding whether repeats can be avoided is NP-complete even for two years.

## Summary (pipeline, original wording)

- **Problem:** Six friends organise a Secret Santa exchange over two Christmases.
- **Method:** Two procedures give the same distribution over complete assignments in each year.
- **Key result:** The probability of any repeat doubles from 1/3 to 2/3, yet the expected number of repeats falls from one to 2/3.
- **Claimed novelty:** Under the first, if anyone draws the same name twice, three friends do so.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.45156v1
- **Key numbers:**
  - 3 reported value (s) — For fixed participants and eligibility, with the years interchangeable, we give an exact linear programme with 3s+1 variables and show how to generate a schedule from its solution. (source: https://arxiv.org/abs/2612.45156v1)
  - 15 reported value — For five people over three years, with only self-gifts excluded, a formulation assigning probabilities to schedules requires 15,180 variables even after grouping schedules that differ only in year ord (source: https://arxiv.org/abs/2612.45156v1)
  - 180 reported value — For five people over three years, with only self-gifts excluded, a formulation assigning probabilities to schedules requires 15,180 variables even after grouping schedules that differ only in year ord (source: https://arxiv.org/abs/2612.45156v1)
  - 61 reported value — The compact formulation requires 61. (source: https://arxiv.org/abs/2612.45156v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Under the first, if anyone draws the same name twice, three friends do so.; We minimise the expected number of repeats subject to a bound on the probability of any repeat.; We also impose a common lower bound on the annual probability of each of the s donor--recipient pairs that occur in at least one feasible assignment.; For fixed participants and eligibility, with the years interchangeable, we give an exact linear programme with 3s+1 variables and show how to generate a schedule from its solution.; We characterise the annual pair probabilities attainable without repeats.; For a family of exchanges we derive the exact trade-off between repeat probability and expected count while keeping all annual pair probabilities fixed.
- Inputs: paper abstract and metadata; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
