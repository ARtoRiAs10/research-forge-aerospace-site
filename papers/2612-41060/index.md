# Finding a Population Having the Better Distribution: Theory and Sequential Search

- Paper: [2612.41060](https://arxiv.org/abs/2612.41060v1)
- Authors: Michael N. Katehakis, Sheldon M. Ross, Tianchi Zhao
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #55 · Score: 0.2979
- Topics: Aerodynamics & CFD

## Abstract

There are infinitely many populations, each either good with known observation density $f$ or bad with known density $g$. An unsampled population is good with prior probability $α$; sampled populations carry posterior probabilities updated by Bayes' rule. In the first problem, sampling continues until some posterior reaches a target threshold $δ$, minimizing the expected sample count. By introducing a discount factor and utilizing Gittins-index theory we show it is always optimal to sample a population currently most likely to be good, extending a result of Chandrasekaran and Karp from Bernoulli to arbitrary densities. In the second problem, each sample costs $1$ and one may stop and accept a population, earning reward $R$ if good. Without restricting policies from revisiting discarded populations, we prove that, from a fresh start, an optimal policy never returns: it discards below $α$, samples on $[α, p^*)$, and accepts at or above $p^*$. We give a necessary and sufficient condition for $p^* = α$ and closed-form bounds on $p^*$, construct monotone lower and upper dynamic-programming sequences converging to the value function and $p^*$ without discounting, and apply the results to wide-area surveillance, target detection, and airframe inspection.

## Summary (pipeline, original wording)

- **Problem:** In the first problem, sampling continues until some posterior reaches a target threshold $δ$, minimizing the expected sample count.
- **Method:** By introducing a discount factor and utilizing Gittins-index theory we show it is always optimal to sample a population currently most likely to be good, extending a result of Chandrasekaran and Karp from Bernoulli to arbitrary densities.
- **Key result:** In the second problem, each sample costs $1$ and one may stop and accept a population, earning reward $R$ if good.
- **Claimed novelty:** In the first problem, sampling continues until some posterior reaches a target threshold $δ$, minimizing the expected sample count.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $or bad with known density$; $. An unsampled population is good with prior probability$; $and one may stop and accept a population, earning reward$
- **Source:** https://arxiv.org/abs/2612.41060v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 2/5 — baseline: potential for adaptation is plausible but unverified
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: An unsampled population is good with prior probability $α$; sampled populations carry posterior probabilities updated by Bayes' rule.; In the first problem, sampling continues until some posterior reaches a target threshold $δ$, minimizing the expected sample count.; By introducing a discount factor and utilizing Gittins-index theory we show it is always optimal to sample a population currently most likely to be good, extending a result of Chandrasekaran and Karp from Bernoulli to ar; Without restricting policies from revisiting discarded populations, we prove that, from a fresh start, an optimal policy never returns: it discards below $α$, samples on $[α, p^*)$, and accepts at or above $p^*$.; We give a necessary and sufficient condition for $p^* = α$ and closed-form bounds on $p^*$, construct monotone lower and upper dynamic-programming sequences converging to the value function and $p^*$ without discounting,
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
