# xAct_bench: Testing AI for theoretical cosmology and gravitational wave physics

- Paper: [2612.35283](https://arxiv.org/abs/2612.35283v1)
- Authors: Johannes Noller, Darpan Dhingra, Neel Shah, Sergi Sirera, Laurens Smulders
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #16 · Score: 0.3265
- Topics: ML for Flight Dynamics

## Abstract

We present xAct_bench, a benchmark that measures how capable current large language models (LLMs) are at research-level calculations in theoretical cosmology and gravitational wave physics. The benchmark contains 20 tasks - manually written, solved and checked - and we assess how well 21 LLMs (e.g. Astra 6.3, Fable 5.2, and Neon) solve these tasks by producing a reproducible, verifiable and explicit derivation in Mathematica/Wolfram with the help of the widely used tensor-algebra package xAct. We find that the benchmark efficiently discriminates between models, and that there are interesting, domain-specific differences in capability when compared with more general LLM benchmarks. We further use our benchmark results to address several related questions of interest, e.g. finding that the choice of harness has a measurable effect, while enabling/disabling web access (perhaps surprisingly) does not measurably affect performance. Interestingly, we also find that in cases where current LLMs fail to produce the correct results, they often do so due to errors of physical judgement/contextual understanding remarkably similar to those a human might make, as opposed to simply incorrectly performing algebra, and indeed sometimes provide (correct) answers in interesting and creative ways beyond what had been envisioned for a given task. Since any benchmark snapshot will age quickly as new LLMs are released, we maintain a live, regularly updated version of xAct_bench at https://www.johannesnoller.co.uk/xAct-bench/.

## Summary (pipeline, original wording)

- **Problem:** We present xAct_bench, a benchmark that measures how capable current large language models (LLMs) are at research-level calculations in theoretical cosmology and gravitational wave physics.
- **Method:** We present xAct_bench, a benchmark that measures how capable current large language models (LLMs) are at research-level calculations in theoretical cosmology and gravitational wave physics.
- **Key result:** The benchmark contains 20 tasks - manually written, solved and checked - and we assess how well 21 LLMs (e.g.
- **Claimed novelty:** Since any benchmark snapshot will age quickly as new LLMs are released, we maintain a live, regularly updated version of xAct_bench at https://www.johannesnoller.co.uk/xAct-bench/.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Interestingly, we also find that in cases where current LLMs fail to produce the correct results, they often do so due to errors of physical judgement/contextual understanding remarkably similar to those a human might make, as opposed to simply incorrectly performing algebra, and indeed sometimes provide (correct) answers in interesting and creative ways beyond what had been envisioned for a given task.
- **Datasets:** MATH
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.35283v1
- **Key numbers:**
  - 20 reported value — The benchmark contains 20 tasks - manually written, solved and checked - and we assess how well 21 LLMs (e.g. (source: https://arxiv.org/abs/2612.35283v1)
  - 21 reported value — The benchmark contains 20 tasks - manually written, solved and checked - and we assess how well 21 LLMs (e.g. (source: https://arxiv.org/abs/2612.35283v1)
  - 6.3 reported value — Astra 6.3, Fable 5.2, and Neon) solve these tasks by producing a reproducible, verifiable and explicit derivation in Mathematica/Wolfram with the help of the widely used tensor-algebra package xAct. (source: https://arxiv.org/abs/2612.35283v1)
  - 5.2 reported value — Astra 6.3, Fable 5.2, and Neon) solve these tasks by producing a reproducible, verifiable and explicit derivation in Mathematica/Wolfram with the help of the widely used tensor-algebra package xAct. (source: https://arxiv.org/abs/2612.35283v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: practical cues: efficient, benchmark
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We present xAct_bench, a benchmark that measures how capable current large language models (LLMs) are at research-level calculations in theoretical cosmology and gravitational wave physics.; The benchmark contains 20 tasks - manually written, solved and checked - and we assess how well 21 LLMs (e.g.; Astra 6.3, Fable 5.2, and Neon) solve these tasks by producing a reproducible, verifiable and explicit derivation in Mathematica/Wolfram with the help of the widely used tensor-algebra package xAct.; We find that the benchmark efficiently discriminates between models, and that there are interesting, domain-specific differences in capability when compared with more general LLM benchmarks.; We further use our benchmark results to address several related questions of interest, e.g.; Interestingly, we also find that in cases where current LLMs fail to produce the correct results, they often do so due to errors of physical judgement/contextual understanding remarkably similar to those a human might ma
- Inputs: paper abstract and metadata; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
