# R3M-WAM: Rethinking End-to-End Memory Supervision for History-Dependent Robotic Manipulation

- Paper: [2612.40741](https://arxiv.org/abs/2612.40741v1)
- Authors: Yiqi Deng, Jiafeng Xu, Haoming Xu, Xiaowen Chang, Xiurui Guo, Yaqing Xu, Hao Dong
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Robotic manipulation is inherently partially observable: similar observations may require different actions depending on interaction history. Many existing vision-language-action (VLA) and world-action model (WAM) policies learn action generation primarily through action-denoising objectives (e.g., diffusion or flow matching), and memory-augmented extensions often inherit these objectives when fine-tuned end-to-end. However, policies trained with these objectives may fit the aggregate action distribution associated with similar observations without adequately resolving history-dependent action choices. This suggests a potential supervision mismatch: action denoising alone may provide an insufficient training signal for learning to extract, retain, and utilize decision relevant memory. We present R3M-WAM (Rethinking Recurrent and Real-Time Memory), a lightweight memory-adaptation framework that strengthens memory learning in pretrained VLA and WAM policies through non-denoising auxiliary supervision, instantiated in this work as latent-action prediction and future-feature prediction. Its fixed-size recurrent state aggregates interaction history through online updates at action-chunk boundaries. The auxiliary branches predict these targets from cur- rent observations and accumulated memory. Designed for plug-and-play integration with large-scale pretrained VLA and WAM policies, R3 M-WAM integrates memory learning into a single stage of downstream post-training or task-specific fine-tuning. Experiments in simulation and on real robots demonstrate strong performance in memory-dependent decision-making and robotic manipulation.

## Summary (pipeline, original wording)

_No summary generated._
