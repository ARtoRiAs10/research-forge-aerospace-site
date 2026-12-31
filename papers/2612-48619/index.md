# Prediction Error Is Not Change: What Teaches a World Model to Notice That the World Changed

- Paper: [2612.48619](https://arxiv.org/abs/2612.48619v1)
- Authors: Shubh Garg, Divyansh Pandey, Kapil Wanaskar, Aman Chadha, Vinija Jain, Gaytri Jena, Amit Sheth
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #50 · Score: 0.3115
- Topics: Guidance, Navigation & Control

## Abstract

World models are often read through their surprise: an observation they failed to predict is taken as news about the world. A robot returning to a room needs exactly this news, but a moved object and a change of daylight, dust or exposure surprise a world model alike. Prediction error says that something is different, not that the world changed. We show that, even in a linear-Gaussian model, training to predict cannot guarantee telling the two apart. In our tests, a large video world model (V-JEPA 2) finds a lighting change more surprising than a moved object once the camera has turned. What separates them is paired supervision, and a robot collects it for free. Each time it opens a drawer or moves an object, its own before/after views show what changed and where. Interaction contrast (IC) adds one term to an action-conditioned patch JEPA. It pushes apart the patches the robot changed and pulls together those it did not, without manual annotations. In held-out simulated houses, IC raises the AUC for "did anything change while I was away?" from 0.54 to 0.77 and beats all seven world-model baselines. On a balanced test where the new view alone carries no answer, only models that combine these pairs with an action-conditioned world model rise above chance (IC 0.64, a supervised loss on the same pairs 0.64). Choosing where to look again by IC's residual makes a robot's memory more accurate, closing 40% of the gap between random choice and an oracle. The gain carries over to an unseen simulator under darkness and dust (+0.28 AUC over DINOv3), to real kitchen videos (+0.17) and to training on 3,753 real robot episodes (+0.09). A world model's surprise is only as meaningful as the pairs it was trained to separate.

## Summary (pipeline, original wording)

- **Problem:** World models are often read through their surprise: an observation they failed to predict is taken as news about the world.
- **Method:** We show that, even in a linear-Gaussian model, training to predict cannot guarantee telling the two apart.
- **Key result:** In our tests, a large video world model (V-JEPA 2) finds a lighting change more surprising than a moved object once the camera has turned.
- **Claimed novelty:** On a balanced test where the new view alone carries no answer, only models that combine these pairs with an action-conditioned world model rise above chance (IC 0.64, a supervised loss on the same pairs 0.64).
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** World models are often read through their surprise: an observation they failed to predict is taken as news about the world.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.48619v1
- **Key numbers:**
  - 0.54 reported value — In held-out simulated houses, IC raises the AUC for "did anything change while I was away?" from 0.54 to 0.77 and beats all seven world-model baselines. (source: https://arxiv.org/abs/2612.48619v1)
  - 0.77 reported value — In held-out simulated houses, IC raises the AUC for "did anything change while I was away?" from 0.54 to 0.77 and beats all seven world-model baselines. (source: https://arxiv.org/abs/2612.48619v1)
  - 0.64 reported value — On a balanced test where the new view alone carries no answer, only models that combine these pairs with an action-conditioned world model rise above chance (IC 0.64, a supervised loss on the same pai (source: https://arxiv.org/abs/2612.48619v1)
  - 0.64 reported value — On a balanced test where the new view alone carries no answer, only models that combine these pairs with an action-conditioned world model rise above chance (IC 0.64, a supervised loss on the same pai (source: https://arxiv.org/abs/2612.48619v1)
  - 40 reported value (%) — Choosing where to look again by IC's residual makes a robot's memory more accurate, closing 40% of the gap between random choice and an oracle. (source: https://arxiv.org/abs/2612.48619v1)
  - 0.28 reported value — The gain carries over to an unseen simulator under darkness and dust (+0.28 AUC over DINOv3), to real kitchen videos (+0.17) and to training on 3,753 real robot episodes (+0.09). (source: https://arxiv.org/abs/2612.48619v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We show that, even in a linear-Gaussian model, training to predict cannot guarantee telling the two apart.; Choosing where to look again by IC's residual makes a robot's memory more accurate, closing 40% of the gap between random choice and an oracle.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
