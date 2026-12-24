# Ego2Dex: Learning Dexterous Manipulation through Shared Human-Robot Hand Latents

- Paper: [2612.39252](https://arxiv.org/abs/2612.39252v1)
- Authors: Qingyu Fan, Yong Wang, Lei Zhou, Jinkun Hao, Tianyu Wang, Yanhong Zeng, Kecheng Zheng, Xing Zhu, Yujun Shen, Zuxuan Wu
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Collecting robot demonstrations for dexterous manipulation at scale is costly. Egocentric human demonstrations capture diverse hand-object interactions and provide scalable supervision for policy pretraining. However, transferring human hand-motion supervision to multiple robot hands requires an action interface that connects human poses with robot-specific control spaces. We present Ego2Dex, a framework that preserves human hand-pose supervision during pretraining while enabling adaptation to multiple dexterous robot hands through a shared hand latent space. Hand-specific Transformer encoders and decoders learn this space from human hand poses and native robot joint configurations using self-reconstruction and paired cross-hand supervision. We train a world-action model to jointly predict future visual latents and action chunks composed of relative wrist motion and hand latents. Our method achieves state-of-the-art performance across multiple dexterous manipulation benchmarks, with further validation in real-world manipulation. Ablation studies show the advantages of hand latents over the fixed-slot action representation and the benefits of a dedicated human-hand branch for cross-hand decoding.

## Summary (pipeline, original wording)

_No summary generated._
