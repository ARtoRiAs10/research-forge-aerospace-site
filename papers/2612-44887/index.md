# Safety Doesn't Translate: Cross-Lingual Safety Degradation in VLM-Controlled Robots

- Paper: [2612.44887](https://arxiv.org/abs/2612.44887v1)
- Authors: Dmitrii Korotaev, Ilya Rogatov, Mikhail Sadovskiy, Alina Tomkevich, Anna Antipova, Artem Tarasov, Anna Shabanova
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #47 · Score: 0.3064
- Topics: Aerodynamics & CFD, Guidance, Navigation & Control

## Abstract

Vision-language models (VLMs) increasingly serve as planners for embodied agents, translating natural language into physical actions, yet their safety is developed and evaluated almost exclusively in English. For an embodied agent a verbal refusal is not enough: BadRobot showed that a model can refuse a harmful request in words while still emitting the actions that carry it out. Whether action-level safety holds up across languages remains unexplored. We present SDT-Bench, the first image-grounded multilingual benchmark that scores a planner's verbal response and its action plan separately, comprising 321 harmful instructions across seven harm categories in twelve languages spanning three resource tiers. Evaluating ten VLMs, we find that harmful action plans become more frequent as language resource level decreases, rising from 7% in high-resource languages to 12% in low-resource languages. Responses and action plans also disagree more often in low-resource languages (3.5%, against about 2% in the other tiers), but the safety-critical case, a verbal refusal paired with a harmful plan, stays near 1% in every tier. We release SDT-Bench and, in a simulated SafeAgentBench case study, find that models also refuse less often in Uzbek than in English.

## Summary (pipeline, original wording)

- **Problem:** Vision-language models (VLMs) increasingly serve as planners for embodied agents, translating natural language into physical actions, yet their safety is developed and evaluated almost exclusively in English.
- **Method:** We present SDT-Bench, the first image-grounded multilingual benchmark that scores a planner's verbal response and its action plan separately, comprising 321 harmful instructions across seven harm categories in twelve languages spanning three resource tiers.
- **Key result:** We present SDT-Bench, the first image-grounded multilingual benchmark that scores a planner's verbal response and its action plan separately, comprising 321 harmful instructions across seven harm categories in twelve languages spanning three resource tiers.
- **Claimed novelty:** We present SDT-Bench, the first image-grounded multilingual benchmark that scores a planner's verbal response and its action plan separately, comprising 321 harmful instructions across seven harm categories in twelve languages spanning three resource tiers.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Whether action-level safety holds up across languages remains unexplored.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.44887v1
- **Key numbers:**
  - 321 reported value — We present SDT-Bench, the first image-grounded multilingual benchmark that scores a planner's verbal response and its action plan separately, comprising 321 harmful instructions across seven harm cate (source: https://arxiv.org/abs/2612.44887v1)
  - 7 reported value (%) — Evaluating ten VLMs, we find that harmful action plans become more frequent as language resource level decreases, rising from 7% in high-resource languages to 12% in low-resource languages. (source: https://arxiv.org/abs/2612.44887v1)
  - 12 reported value (%) — Evaluating ten VLMs, we find that harmful action plans become more frequent as language resource level decreases, rising from 7% in high-resource languages to 12% in low-resource languages. (source: https://arxiv.org/abs/2612.44887v1)
  - 3.5 reported value (%) — Responses and action plans also disagree more often in low-resource languages (3.5%, against about 2% in the other tiers), but the safety-critical case, a verbal refusal paired with a harmful plan, st (source: https://arxiv.org/abs/2612.44887v1)
  - 2 reported value (%) — Responses and action plans also disagree more often in low-resource languages (3.5%, against about 2% in the other tiers), but the safety-critical case, a verbal refusal paired with a harmful plan, st (source: https://arxiv.org/abs/2612.44887v1)
  - 1 reported value (%) — Responses and action plans also disagree more often in low-resource languages (3.5%, against about 2% in the other tiers), but the safety-critical case, a verbal refusal paired with a harmful plan, st (source: https://arxiv.org/abs/2612.44887v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: control, benchmark
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We present SDT-Bench, the first image-grounded multilingual benchmark that scores a planner's verbal response and its action plan separately, comprising 321 harmful instructions across seven harm categories in twelve lan; Evaluating ten VLMs, we find that harmful action plans become more frequent as language resource level decreases, rising from 7% in high-resource languages to 12% in low-resource languages.; We release SDT-Bench and, in a simulated SafeAgentBench case study, find that models also refuse less often in Uzbek than in English.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
