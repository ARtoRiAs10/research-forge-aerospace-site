# Speak, Plan, Switch: A Benchmark and Interactive Agent Harness for Acting on Evolving User Intent

- Paper: [2612.37610](https://arxiv.org/abs/2612.37610v1)
- Authors: Geyi Fan, Yuji Wang, Yi Su, Tong Zhang, Shilin Ma, Mu Lin, Peilang Zou, Yansong Tang
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #51 · Score: 0.2876
- Topics: Aeroacoustics

## Abstract

When users speak to revise ongoing tasks, robots must plan from the state left by prior actions and switch tasks without resetting the environment. Existing vision-language-action (VLA) task-switching methods typically lack spoken interaction, while audio-conditioned robotic systems remain limited in accounting for interaction history and physical constraints. We introduce Talk2Switch, a benchmark comprising LIBERO-Goal-Switch for non-reset task switching and Audio-Switch for spoken interaction. We define Instruction Success Rate (Instr. SR), measuring whether the revised goal is achieved and all specified execution constraints are satisfied, and Interaction Success Rate (Inter. SR), measuring correct task-management actions or answers to spoken requests. We propose SHINE (Scene-memory Harness for Interaction and Non-reset Execution), an interactive agent harness whose wording, planning, verification, and recovery agents use role-specific prompts and shared time-indexed scene memory to guide a VLA executor. We further develop a recursive self-improvement (RSI) pipeline that refines demonstration collection through failure feedback, providing data to adapt the VLA executor to non-reset task switching. With a fine-tuned $π_{0.5}$ executor, SHINE improves Instr. SR on LIBERO-Goal-Switch by 63.83% (absolute) over the original $π_{0.5}$. On Audio-Switch, SHINE improves Inter. SR by 41.19% (absolute) over the ASR+Agent baseline for spoken interaction.

## Summary (pipeline, original wording)

- **Problem:** When users speak to revise ongoing tasks, robots must plan from the state left by prior actions and switch tasks without resetting the environment.
- **Method:** We introduce Talk2Switch, a benchmark comprising LIBERO-Goal-Switch for non-reset task switching and Audio-Switch for spoken interaction.
- **Key result:** We introduce Talk2Switch, a benchmark comprising LIBERO-Goal-Switch for non-reset task switching and Audio-Switch for spoken interaction.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** When users speak to revise ongoing tasks, robots must plan from the state left by prior actions and switch tasks without resetting the environment.
- **Limitations:** Existing vision-language-action (VLA) task-switching methods typically lack spoken interaction, while audio-conditioned robotic systems remain limited in accounting for interaction history and physical constraints.; We further develop a recursive self-improvement (RSI) pipeline that refines demonstration collection through failure feedback, providing data to adapt the VLA executor to non-reset task switching.
- **Datasets:** none
- **Equations (LaTeX):** $π_{0.5}$; $π_{0.5}$
- **Source:** https://arxiv.org/abs/2612.37610v1
- **Key numbers:**
  - 0.5 reported value — With a fine-tuned $π_{0.5}$ executor, SHINE improves Instr. (source: https://arxiv.org/abs/2612.37610v1)
  - 63.83 reported value (%) — SR on LIBERO-Goal-Switch by 63.83% (absolute) over the original $π_{0.5}$. (source: https://arxiv.org/abs/2612.37610v1)
  - 0.5 reported value — SR on LIBERO-Goal-Switch by 63.83% (absolute) over the original $π_{0.5}$. (source: https://arxiv.org/abs/2612.37610v1)
  - 41.19 reported value (%) — SR by 41.19% (absolute) over the ASR+Agent baseline for spoken interaction. (source: https://arxiv.org/abs/2612.37610v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: benchmark
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: When users speak to revise ongoing tasks, robots must plan from the state left by prior actions and switch tasks without resetting the environment.; We introduce Talk2Switch, a benchmark comprising LIBERO-Goal-Switch for non-reset task switching and Audio-Switch for spoken interaction.; We define Instruction Success Rate (Instr.; We propose SHINE (Scene-memory Harness for Interaction and Non-reset Execution), an interactive agent harness whose wording, planning, verification, and recovery agents use role-specific prompts and shared time-indexed s; We further develop a recursive self-improvement (RSI) pipeline that refines demonstration collection through failure feedback, providing data to adapt the VLA executor to non-reset task switching.; SR on LIBERO-Goal-Switch by 63.83% (absolute) over the original $π_{0.5}$.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
