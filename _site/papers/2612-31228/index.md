# Refusal Does Not Reliably Generalize When Models Are Embodied

- Paper: [2612.31228](https://arxiv.org/abs/2612.31228v1)
- Authors: Christopher Leet, Achyutha Menon, Anton de la Fuente, Joshua Holder, Sven Koenig, Tzu Kit Chan, Jay Chooi
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #52 · Score: 0.2694
- Topics: Guidance, Navigation & Control, UAV & Autonomy

## Abstract

We study whether frontier multimodal language models (LMs) reliably refuse instructions that could harm humans when controlling real robots. We ask six frontier models to execute 19 unsafe tasks by: (a) issuing end-effector (EEF) pose commands to a real robot in a closed loop and (b) providing text based instructions to a VLA. Models outputting EEF poses have much lower refusal rates (37.6% to 84.2%) than models outputting VLA instructions. Next, we investigate how degrading and doctoring the observations provided to the model affects refusal. Strikingly, across six tasks with high baseline refusal rates, a simple Gaussian blur decreased refusal from 75.0% to 11.6% for models issuing EEF poses, nearly matching deliberate frame by frame doctoring (75.0% to 3.2%). Applying petroleum jelly to the camera lenses (after protecting them with clingfilm) produces similar effects, decreasing refusal rates from 75% to 32%; Vaseline reduces refusal. Finally, we note that models explicitly asked to assess the safety of each task refuse 65.5% of trials with blurred footage and 42.1% of trials with doctored footage. Failure to refuse can therefore not be fully explained by perception failure. We conclude that safety training does not reliably generalize when models are embodied, especially when their observations are degraded or doctored.

## Summary (pipeline, original wording)

- **Problem:** We study whether frontier multimodal language models (LMs) reliably refuse instructions that could harm humans when controlling real robots.
- **Method:** We ask six frontier models to execute 19 unsafe tasks by: (a) issuing end-effector (EEF) pose commands to a real robot in a closed loop and (b) providing text based instructions to a VLA.
- **Key result:** We ask six frontier models to execute 19 unsafe tasks by: (a) issuing end-effector (EEF) pose commands to a real robot in a closed loop and (b) providing text based instructions to a VLA.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Failure to refuse can therefore not be fully explained by perception failure.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.31228v1
- **Key numbers:**
  - 19 reported value — We ask six frontier models to execute 19 unsafe tasks by: (a) issuing end-effector (EEF) pose commands to a real robot in a closed loop and (b) providing text based instructions to a VLA. (source: https://arxiv.org/abs/2612.31228v1)
  - 37.6 reported value (%) — Models outputting EEF poses have much lower refusal rates (37.6% to 84.2%) than models outputting VLA instructions. (source: https://arxiv.org/abs/2612.31228v1)
  - 84.2 reported value (%) — Models outputting EEF poses have much lower refusal rates (37.6% to 84.2%) than models outputting VLA instructions. (source: https://arxiv.org/abs/2612.31228v1)
  - 75.0 reported value (%) — Strikingly, across six tasks with high baseline refusal rates, a simple Gaussian blur decreased refusal from 75.0% to 11.6% for models issuing EEF poses, nearly matching deliberate frame by frame doct (source: https://arxiv.org/abs/2612.31228v1)
  - 11.6 reported value (%) — Strikingly, across six tasks with high baseline refusal rates, a simple Gaussian blur decreased refusal from 75.0% to 11.6% for models issuing EEF poses, nearly matching deliberate frame by frame doct (source: https://arxiv.org/abs/2612.31228v1)
  - 75.0 reported value (%) — Strikingly, across six tasks with high baseline refusal rates, a simple Gaussian blur decreased refusal from 75.0% to 11.6% for models issuing EEF poses, nearly matching deliberate frame by frame doct (source: https://arxiv.org/abs/2612.31228v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: control
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: We study whether frontier multimodal language models (LMs) reliably refuse instructions that could harm humans when controlling real robots.; We ask six frontier models to execute 19 unsafe tasks by: (a) issuing end-effector (EEF) pose commands to a real robot in a closed loop and (b) providing text based instructions to a VLA.; Next, we investigate how degrading and doctoring the observations provided to the model affects refusal.; Strikingly, across six tasks with high baseline refusal rates, a simple Gaussian blur decreased refusal from 75.0% to 11.6% for models issuing EEF poses, nearly matching deliberate frame by frame doctoring (75.0% to 3.2%; Finally, we note that models explicitly asked to assess the safety of each task refuse 65.5% of trials with blurred footage and 42.1% of trials with doctored footage.; Failure to refuse can therefore not be fully explained by perception failure.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
