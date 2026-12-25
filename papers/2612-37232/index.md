# StreamingRUA: Physical Choices Are All You Need for Streaming Robot-Use Agents

- Paper: [2612.37232](https://arxiv.org/abs/2612.37232v1)
- Authors: Ruotong Wang
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #17 · Score: 0.3637
- Topics: Guidance, Navigation & Control, Aerodynamics & CFD

## Abstract

A streaming robot-use agent moves while its large language model (LLM) is still deciding what to do. Because of model latency, the motion comes before the answer and uses up the robot's ability to carry the answer out. We ask which future requests stay within its power. Under a fixed reporting protocol, the sets of requests that one policy can keep achievable, the robot's physical choices, determine the best guaranteed success for every prior over requests. They shrink in two ways. Each command shared before a report makes more pairs of requests incompatible, whatever the motion. The motion itself takes single requests out of reach. For independently bounded axes, one separation law gives the exact condition for both. On seven simulated arms, one motion serves two requests in 92.5% of cases on one side of the predicted boundary and in 2.4% on the other. Once a request is named, the outcome follows its margin, the reach left to spare when the report arrives. The sign of the margin classifies 98.9% of outcomes across five controllers on a Panda arm, and a rule that maximizes margin closes the gap between two planners that predict the same success. The law also forecasts when preserving choices begins to pay on an actuator with hidden lag and backlash. With a full-duplex model that hears a correction while it speaks, the resulting controller keeps the final request reachable 0.78 s longer than following the latest command. Finally, hearing a correction early differs from having to act on it early. In a catching task, turning 10 ms later raises success by 12.34 points, mostly because the arm then clears a falling parcel. An instruction is worth what the robot's motion has left it able to change.

## Summary (pipeline, original wording)

- **Problem:** A streaming robot-use agent moves while its large language model (LLM) is still deciding what to do.
- **Method:** Because of model latency, the motion comes before the answer and uses up the robot's ability to carry the answer out.
- **Key result:** Under a fixed reporting protocol, the sets of requests that one policy can keep achievable, the robot's physical choices, determine the best guaranteed success for every prior over requests.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.37232v1
- **Key numbers:**
  - 92.5 reported value (%) — On seven simulated arms, one motion serves two requests in 92.5% of cases on one side of the predicted boundary and in 2.4% on the other. (source: https://arxiv.org/abs/2612.37232v1)
  - 2.4 reported value (%) — On seven simulated arms, one motion serves two requests in 92.5% of cases on one side of the predicted boundary and in 2.4% on the other. (source: https://arxiv.org/abs/2612.37232v1)
  - 98.9 reported value (%) — The sign of the margin classifies 98.9% of outcomes across five controllers on a Panda arm, and a rule that maximizes margin closes the gap between two planners that predict the same success. (source: https://arxiv.org/abs/2612.37232v1)
  - 0.78 reported value (s) — With a full-duplex model that hears a correction while it speaks, the resulting controller keeps the final request reachable 0.78 s longer than following the latest command. (source: https://arxiv.org/abs/2612.37232v1)
  - 10 reported value (ms) — In a catching task, turning 10 ms later raises success by 12.34 points, mostly because the arm then clears a falling parcel. (source: https://arxiv.org/abs/2612.37232v1)
  - 12.34 reported value — In a catching task, turning 10 ms later raises success by 12.34 points, mostly because the arm then clears a falling parcel. (source: https://arxiv.org/abs/2612.37232v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: real-time, control
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We ask which future requests stay within its power.; Finally, hearing a correction early differs from having to act on it early.; In a catching task, turning 10 ms later raises success by 12.34 points, mostly because the arm then clears a falling parcel.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
