# Autonomous Agentic Learning of Manipulation Skills from a Single Teleoperation Demonstration

- Paper: [2612.35284](https://arxiv.org/abs/2612.35284v1)
- Authors: Jing Liu, Toshiaki Koike-Akino, Ye Wang, Alexander Schperberg, Kei Suzuki, Pu Wang, Moitreya Chatterjee, Daniel Nikovski
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #37 · Score: 0.2855
- Topics: Guidance, Navigation & Control, UAV & Autonomy

## Abstract

Agentic manipulation policies (AMP), in which a frontier model stays in the control loop and commands the robot through code and tools, have recently achieved strong results, and with a persistent memory they can learn from experience without weight updates. We applied such agents to a humanoid task: rotating a face-down tabletop on a bench while keeping it flat and supported. In our run, AMP with generated fixed skills turned the tabletop 21$^\circ$ of the required 90$^\circ$, and AMP with adaptive skills learned from nine trials of experience reached 57$^\circ$ in its tenth trial, with 96.3% of the tabletop on the bench. We ask whether a single human teleoperation demonstration can help an agent master the needed skills effectively and efficiently, and go beyond imitating it. We propose Autonomous Agentic Learning of Manipulation Skills from a Single Teleoperation Demonstration (AALS-1T): after the initial attempt with fixed skills fails, a skill-learning agent finds the missing skills, looks for them in one demonstration, micro-practices each skill separately in simulation from states it chooses, and then refines the composed skill, as tools/skills for the agentic manipulation policy, through curriculum learning on the whole task: e.g., first efficacy & efficiency, then safety, then robustness to the initial state. In the tabletop rotation experiment, AALS-1T consistently outperformed the baselines in rotation accuracy, reaching the target orientation from all seven tested starting orientations with the entire tabletop on the bench at the end of each run. The learned skills also generalize to unpracticed reverse-direction rotation target.

## Summary (pipeline, original wording)

- **Problem:** Agentic manipulation policies (AMP), in which a frontier model stays in the control loop and commands the robot through code and tools, have recently achieved strong results, and with a persistent memory they can learn from experience without weight updates.
- **Method:** We propose Autonomous Agentic Learning of Manipulation Skills from a Single Teleoperation Demonstration (AALS-1T): after the initial attempt with fixed skills fails, a skill-learning agent finds the missing skills, looks for them in one demonstration, micro-practices each skill separately in simulation from states it chooses, and then refines the composed skill, as tools/skills for the agentic manipulation policy, through curriculum learning on the whole task: e.g., first efficacy & efficiency, then safety, then robustness to the initial state.
- **Key result:** Agentic manipulation policies (AMP), in which a frontier model stays in the control loop and commands the robot through code and tools, have recently achieved strong results, and with a persistent memory they can learn from experience without weight updates.
- **Claimed novelty:** We propose Autonomous Agentic Learning of Manipulation Skills from a Single Teleoperation Demonstration (AALS-1T): after the initial attempt with fixed skills fails, a skill-learning agent finds the missing skills, looks for them in one demonstration, micro-practices each skill separately in simulation from states it chooses, and then refines the composed skill, as tools/skills for the agentic man
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** We propose Autonomous Agentic Learning of Manipulation Skills from a Single Teleoperation Demonstration (AALS-1T): after the initial attempt with fixed skills fails, a skill-learning agent finds the missing skills, looks for them in one demonstration, micro-practices each skill separately in simulation from states it chooses, and then refines the composed skill, as tools/skills for the agentic manipulation policy, through curriculum learning on the whole task: e.g., first efficacy & efficiency, then safety, then robustness to the initial state.
- **Datasets:** none
- **Equations (LaTeX):** $^\circ$; $^\circ$; $^\circ$
- **Source:** https://arxiv.org/abs/2612.35284v1
- **Key numbers:**
  - 21 reported value — In our run, AMP with generated fixed skills turned the tabletop 21$^\circ$ of the required 90$^\circ$, and AMP with adaptive skills learned from nine trials of experience reached 57$^\circ$ in its ten (source: https://arxiv.org/abs/2612.35284v1)
  - 90 reported value — In our run, AMP with generated fixed skills turned the tabletop 21$^\circ$ of the required 90$^\circ$, and AMP with adaptive skills learned from nine trials of experience reached 57$^\circ$ in its ten (source: https://arxiv.org/abs/2612.35284v1)
  - 57 reported value — In our run, AMP with generated fixed skills turned the tabletop 21$^\circ$ of the required 90$^\circ$, and AMP with adaptive skills learned from nine trials of experience reached 57$^\circ$ in its ten (source: https://arxiv.org/abs/2612.35284v1)
  - 96.3 reported value (%) — In our run, AMP with generated fixed skills turned the tabletop 21$^\circ$ of the required 90$^\circ$, and AMP with adaptive skills learned from nine trials of experience reached 57$^\circ$ in its ten (source: https://arxiv.org/abs/2612.35284v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: efficient, control
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We applied such agents to a humanoid task: rotating a face-down tabletop on a bench while keeping it flat and supported.; We ask whether a single human teleoperation demonstration can help an agent master the needed skills effectively and efficiently, and go beyond imitating it.; We propose Autonomous Agentic Learning of Manipulation Skills from a Single Teleoperation Demonstration (AALS-1T): after the initial attempt with fixed skills fails, a skill-learning agent finds the missing skills, looks
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
