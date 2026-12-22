# Whencananoptimal control be learned from noisy data? Adichotomy for parabolic equations with an unknown potential

- Paper: [2612.35069](https://arxiv.org/abs/2612.35069v1)
- Authors: Mifiamba Soma, Elisée Gouba, Somdouda Sawadogo
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #43 · Score: 0.2835
- Topics: Guidance, Navigation & Control, Aeroacoustics, Aerodynamics & CFD

## Abstract

We consider the optimal control of a parabolic equation whose potential is an unknown function, observed only through noisy measurements of an experiment. We ask whether the optimal control can be learned at the parametric rate, that is with an excess cost of order $\varepsilon^2$ for a noise level $\varepsilon$, although the potential itself cannot be estimated at this rate. We introduce a learnability number $\cN(a_0)\in[0,\infty]$ and prove that the local minimax excess cost is $\frac{\varepsilon^2}{2}\cN(a_0)$ at first order, for every method that maps the data to a control. The number is finite exactly when the sensitivity of the control factors through the experiment with a Hilbert--Schmidt operator. We show that this holds for finitely many actuators with full observation, and fails for a control distributed in the whole domain in an explicit model, where we also give the slower rate. We prove that $\cN(a_0)$ is the smallest trace of a weight for which an observability inequality holds for the linearized experiment: learning a control is dual to observing, in the spirit of the Hilbert Uniqueness Method. A short full field observation window is enough for finitely many actuators, and in a one-dimensional model any observation region is enough, although the potential is then not stably identifiable. Thus the identifiability of the model is not the right criterion for learning a control: what matters is the information in the directions to which the control is sensitive. Numerical tests in one and two space dimensions illustrate the dichotomy, the role of the observation region and an implementable policy.

## Summary (pipeline, original wording)

- **Problem:** We consider the optimal control of a parabolic equation whose potential is an unknown function, observed only through noisy measurements of an experiment.
- **Method:** We introduce a learnability number $\cN(a_0)\in[0,\infty]$ and prove that the local minimax excess cost is $\frac{\varepsilon^2}{2}\cN(a_0)$ at first order, for every method that maps the data to a control.
- **Key result:** We ask whether the optimal control can be learned at the parametric rate, that is with an excess cost of order $\varepsilon^2$ for a noise level $\varepsilon$, although the potential itself cannot be estimated at this rate.
- **Claimed novelty:** We introduce a learnability number $\cN(a_0)\in[0,\infty]$ and prove that the local minimax excess cost is $\frac{\varepsilon^2}{2}\cN(a_0)$ at first order, for every method that maps the data to a control.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** We consider the optimal control of a parabolic equation whose potential is an unknown function, observed only through noisy measurements of an experiment.
- **Limitations:** We show that this holds for finitely many actuators with full observation, and fails for a control distributed in the whole domain in an explicit model, where we also give the slower rate.
- **Datasets:** none
- **Equations (LaTeX):** $\varepsilon^2$; $\varepsilon$; $\cN(a_0)\in[0,\infty]$
- **Source:** https://arxiv.org/abs/2612.35069v1

## Buildability

- Method family: trajectory_optimizer
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (trajectory_optimizer); +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (trajectory_optimizer); +1: practical cues: control
- Compute: CPU sufficient for the prototype; original may use larger numerical studies.
- Algorithm steps: We consider the optimal control of a parabolic equation whose potential is an unknown function, observed only through noisy measurements of an experiment.; We ask whether the optimal control can be learned at the parametric rate, that is with an excess cost of order $\varepsilon^2$ for a noise level $\varepsilon$, although the potential itself cannot be estimated at this ra; We introduce a learnability number $\cN(a_0)\in[0,\infty]$ and prove that the local minimax excess cost is $\frac{\varepsilon^2}{2}\cN(a_0)$ at first order, for every method that maps the data to a control.; We show that this holds for finitely many actuators with full observation, and fails for a control distributed in the whole domain in an explicit model, where we also give the slower rate.; We prove that $\cN(a_0)$ is the smallest trace of a weight for which an observability inequality holds for the linearized experiment: learning a control is dual to observing, in the spirit of the Hilbert Uniqueness Metho; A short full field observation window is enough for finitely many actuators, and in a one-dimensional model any observation region is enough, although the potential is then not stably identifiable.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template trajectory_optimizer
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
