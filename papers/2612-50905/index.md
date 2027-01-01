# Free a Few, Lock the Rest: Fast Rescheduling under Dense Plant Rules with LLM-Written Selectors

- Paper: [2612.50905](https://arxiv.org/abs/2612.50905v1)
- Authors: Marius Dragic, Alexandre Rio, Ruben Ifrah
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #6 · Score: 0.3888
- Topics: Hypersonics, Aerodynamics & CFD

## Abstract

When a disruption hits a factory, the schedule must be repaired within seconds, and the new schedule must respect every plant rule, not only the classical job-shop constraints. We introduce RepairBench, a repair benchmark of 145 tasks built on ten flexible job shops of 500 operations, each with 50 to 300 plant rules written in English, of 27 types modelled on the rules of real industrial clients. Each task applies one disruption (a machine breakdown, a rush order or a slowdown), and a rule checker is the only judge of feasibility. The classical right-shift repairs none of the 145 tasks. We propose Scoped Repair, a large neighbourhood search in which a selector frees a small set of operations (40 at first); the others keep their machine and their order but may still move in time, and CP-SAT re-solves the full model under these locks. An LLM maps each rule to a solver template with its parameters and writes the selector once, without seeing any task. On the RepairBench test tasks, Scoped Repair finds a valid schedule 7 times faster than CP-SAT on the full model (median 3.8 s against 27.9 s on the runs both repair). It also repairs more runs (88% against 73%), most of all at 300 rules (65% against 37%), with almost the same makespan (0.25% higher in the median).

## Summary (pipeline, original wording)

- **Problem:** When a disruption hits a factory, the schedule must be repaired within seconds, and the new schedule must respect every plant rule, not only the classical job-shop constraints.
- **Method:** We introduce RepairBench, a repair benchmark of 145 tasks built on ten flexible job shops of 500 operations, each with 50 to 300 plant rules written in English, of 27 types modelled on the rules of real industrial clients.
- **Key result:** We introduce RepairBench, a repair benchmark of 145 tasks built on ten flexible job shops of 500 operations, each with 50 to 300 plant rules written in English, of 27 types modelled on the rules of real industrial clients.
- **Claimed novelty:** When a disruption hits a factory, the schedule must be repaired within seconds, and the new schedule must respect every plant rule, not only the classical job-shop constraints.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.50905v1
- **Key numbers:**
  - 145 reported value — We introduce RepairBench, a repair benchmark of 145 tasks built on ten flexible job shops of 500 operations, each with 50 to 300 plant rules written in English, of 27 types modelled on the rules of re (source: https://arxiv.org/abs/2612.50905v1)
  - 500 reported value — We introduce RepairBench, a repair benchmark of 145 tasks built on ten flexible job shops of 500 operations, each with 50 to 300 plant rules written in English, of 27 types modelled on the rules of re (source: https://arxiv.org/abs/2612.50905v1)
  - 50 reported value — We introduce RepairBench, a repair benchmark of 145 tasks built on ten flexible job shops of 500 operations, each with 50 to 300 plant rules written in English, of 27 types modelled on the rules of re (source: https://arxiv.org/abs/2612.50905v1)
  - 300 reported value — We introduce RepairBench, a repair benchmark of 145 tasks built on ten flexible job shops of 500 operations, each with 50 to 300 plant rules written in English, of 27 types modelled on the rules of re (source: https://arxiv.org/abs/2612.50905v1)
  - 27 reported value — We introduce RepairBench, a repair benchmark of 145 tasks built on ten flexible job shops of 500 operations, each with 50 to 300 plant rules written in English, of 27 types modelled on the rules of re (source: https://arxiv.org/abs/2612.50905v1)
  - 145 reported value — The classical right-shift repairs none of the 145 tasks. (source: https://arxiv.org/abs/2612.50905v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: benchmark, fast
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We introduce RepairBench, a repair benchmark of 145 tasks built on ten flexible job shops of 500 operations, each with 50 to 300 plant rules written in English, of 27 types modelled on the rules of real industrial client; We propose Scoped Repair, a large neighbourhood search in which a selector frees a small set of operations (40 at first); the others keep their machine and their order but may still move in time, and CP-SAT re-solves the
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
