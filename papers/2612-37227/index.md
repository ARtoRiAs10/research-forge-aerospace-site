# Learning to Generalize across Visual Domains for Vision-Language-Action Models

- Paper: [2612.37227](https://arxiv.org/abs/2612.37227v1)
- Authors: Haoyu Zhang, Yiyang Chen, Yuwei Wu, Mingyang Gao, Guoxi Zhang, Xilin Wang, Zhi Gao, Jin Chen, Yunde Jia, Lifeng Fan
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

While Vision-Language-Action (VLA) models excel at mapping multimodal inputs to complex robotic actions within their training distributions, their success drops sharply under novel visual shifts (e.g., altered lighting or shifted camera poses), where fine-tuning requires costly target-domain data or gradient updates that hinder rapid deployment. To address this, we present COMET, a COndition-aware METa-learning framework that adapts VLA models to out-of-distribution visual domains. Specifically, we optimize a hypernetwork end-to-end across diverse visual domains using the action objective of the base VLA model. By encoding semantic and geometric representations, the hypernetwork directly outputs condition-specific LoRA weights. This single forward pass instantly adapts the frozen model to unseen environments, bypassing test-time fine-tuning or gradient updates. The framework remains model-agnostic, supporting VLA models with a differentiable action objective. To evaluate adaptation under various visual domains, we introduce the Ladder benchmark, a severity-graded evaluation protocol built upon LIBERO and RoboTwin, each grading several visual perturbation axes at three severity levels with compound conditions combining up to four simultaneous shifts. Extensive evaluations across simulations and real-world deployments demonstrate that COMET achieves robust out-of-domain adaptation across visual perturbation axes without compromising in-domain performance. The project page is at here.

## Summary (pipeline, original wording)

_No summary generated._
