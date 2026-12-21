# A Residential Heat-Pump Virtual Power Plant: Scalable Flexibility Aggregation and Dispatch for Wholesale Markets

- Paper: [2612.31039](https://arxiv.org/abs/2612.31039v1)
- Authors: Thijs Peirelinck, Gargya Gokhale, Jonas Van Gompel, Muhammad Hafeez Saeed
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #50 · Score: 0.2697
- Topics: Aerodynamics & CFD, Guidance, Navigation & Control, Space Systems

## Abstract

Power systems with a growing share of intermittent renewable generation need increasing amounts of flexibility. Heat pumps create such a resource: the thermal inertia of buildings allows the heat pump's consumption to be shifted in time without sacrificing comfort. This flexibility can be exploited on wholesale energy markets by actively managing a fleet's day-ahead and imbalance market positions. Doing so is challenging, however: the aggregate flexibility of a heat-pump fleet has no tractable exact description and coordinating many homes in real time scales poorly with fleet size. This paper presents an aggregation-and-dispatch method that addresses these challenges by pricing flexibility rather than modelling it. Day-ahead, a model of the fleet's aggregate flexibility is learned directly from operating data and used to commit a cost-optimal consumption plan. In real time, the plan is delivered by ranking homes on a learned activation price for shifting their heating, and switching on the cheapest homes first. In simulation on a 200-home fleet over three Belgian winters, dispatch delivers the committed plan with an imbalance of about 11% of the committed energy. Combining day-ahead arbitrage with imbalance-market positions cuts total procurement cost by 14% to 37%.

## Summary (pipeline, original wording)

- **Problem:** Doing so is challenging, however: the aggregate flexibility of a heat-pump fleet has no tractable exact description and coordinating many homes in real time scales poorly with fleet size.
- **Method:** This paper presents an aggregation-and-dispatch method that addresses these challenges by pricing flexibility rather than modelling it.
- **Key result:** In simulation on a 200-home fleet over three Belgian winters, dispatch delivers the committed plan with an imbalance of about 11% of the committed energy.
- **Claimed novelty:** In real time, the plan is delivered by ranking homes on a learned activation price for shifting their heating, and switching on the cheapest homes first.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Doing so is challenging, however: the aggregate flexibility of a heat-pump fleet has no tractable exact description and coordinating many homes in real time scales poorly with fleet size.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.31039v1
- **Key numbers:**
  - 200 reported value — In simulation on a 200-home fleet over three Belgian winters, dispatch delivers the committed plan with an imbalance of about 11% of the committed energy. (source: https://arxiv.org/abs/2612.31039v1)
  - 11 reported value (%) — In simulation on a 200-home fleet over three Belgian winters, dispatch delivers the committed plan with an imbalance of about 11% of the committed energy. (source: https://arxiv.org/abs/2612.31039v1)
  - 14 reported value (%) — Combining day-ahead arbitrage with imbalance-market positions cuts total procurement cost by 14% to 37%. (source: https://arxiv.org/abs/2612.31039v1)
  - 37 reported value (%) — Combining day-ahead arbitrage with imbalance-market positions cuts total procurement cost by 14% to 37%. (source: https://arxiv.org/abs/2612.31039v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 2/5 — baseline: potential for adaptation is plausible but unverified
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: This flexibility can be exploited on wholesale energy markets by actively managing a fleet's day-ahead and imbalance market positions.; This paper presents an aggregation-and-dispatch method that addresses these challenges by pricing flexibility rather than modelling it.; In real time, the plan is delivered by ranking homes on a learned activation price for shifting their heating, and switching on the cheapest homes first.; Combining day-ahead arbitrage with imbalance-market positions cuts total procurement cost by 14% to 37%.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
