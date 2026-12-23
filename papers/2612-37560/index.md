# CooperTrace: Cooperative Multi-Modal End-to-End Motion Prediction via V2X Communication

- Paper: [2612.37560](https://arxiv.org/abs/2612.37560v1)
- Authors: Bo Wu, Dylan Wong, Jerry Li, Jiachen Li, Hang Qiu
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #41 · Score: 0.2904
- Topics: UAV & Autonomy, Aerodynamics & CFD, Aeroacoustics, Guidance, Navigation & Control

## Abstract

Modern autonomous driving stacks transition from modular pipelines to end-to-end learning frameworks. Equipped with diverse sensing modalities, autonomous vehicles are increasingly robust to sensor degradation and long-tail events. In the meantime, leveraging Vehicle-to-everything (V2X) communication, recent cooperative autonomy research also expands from perception to downstream tasks, demonstrating the benefits of situational awareness beyond individual sensing range. However, it is unclear how multi-modal sensing would interact with the end-to-end learning paradigm in the V2X setting. In this paper, we present CooperTrace, a cooperative, multi-modal, and end-to-end motion prediction framework to explore the feasibility and efficacy of this three-fold combination. CooperTrace fuses LiDAR and camera at every agent, attends to the features of connected agents, and trains the forecaster on explicit tracker-generated cooperative histories. Under a unified protocol that counts the agents each method misses, we find that recent query-centric cooperative systems lose accuracy by discarding explicit coordinates and training without realistic tracker noise. Extensive evaluations on both simulated and real-world cooperative datasets show that CooperTrace achieves up to 67% lower minADE@5s and 173% higher MOTA than the state-of-the-art methods. We further evaluate its cooperative gains under emulated sensor degradation, applied to simulated and real-world sensor data, partner delays, and compressed communication. CooperTrace's multi-modal multi-agent fusion maintains stable performance across these settings and degrades gracefully when one modality becomes unavailable, and its features can be compressed from 18 MB to 13.5 KB per partner per frame at a cost of only 1.5 points of detection mAP_BEV. The project page is at https://cisl.ucr.edu/CooperTrace.

## Summary (pipeline, original wording)

- **Problem:** However, it is unclear how multi-modal sensing would interact with the end-to-end learning paradigm in the V2X setting.
- **Method:** In this paper, we present CooperTrace, a cooperative, multi-modal, and end-to-end motion prediction framework to explore the feasibility and efficacy of this three-fold combination.
- **Key result:** In the meantime, leveraging Vehicle-to-everything (V2X) communication, recent cooperative autonomy research also expands from perception to downstream tasks, demonstrating the benefits of situational awareness beyond individual sensing range.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** However, it is unclear how multi-modal sensing would interact with the end-to-end learning paradigm in the V2X setting.; CooperTrace's multi-modal multi-agent fusion maintains stable performance across these settings and degrades gracefully when one modality becomes unavailable, and its features can be compressed from 18 MB to 13.5 KB per partner per frame at a cost of only 1.5 points of detection mAP_BEV.
- **Limitations:** However, it is unclear how multi-modal sensing would interact with the end-to-end learning paradigm in the V2X setting.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.37560v1
- **Key numbers:**
  - 67 reported value (%) — Extensive evaluations on both simulated and real-world cooperative datasets show that CooperTrace achieves up to 67% lower minADE@5s and 173% higher MOTA than the state-of-the-art methods. (source: https://arxiv.org/abs/2612.37560v1)
  - 5 reported value (s) — Extensive evaluations on both simulated and real-world cooperative datasets show that CooperTrace achieves up to 67% lower minADE@5s and 173% higher MOTA than the state-of-the-art methods. (source: https://arxiv.org/abs/2612.37560v1)
  - 173 reported value (%) — Extensive evaluations on both simulated and real-world cooperative datasets show that CooperTrace achieves up to 67% lower minADE@5s and 173% higher MOTA than the state-of-the-art methods. (source: https://arxiv.org/abs/2612.37560v1)
  - 18 reported value — CooperTrace's multi-modal multi-agent fusion maintains stable performance across these settings and degrades gracefully when one modality becomes unavailable, and its features can be compressed from 1 (source: https://arxiv.org/abs/2612.37560v1)
  - 13.5 reported value — CooperTrace's multi-modal multi-agent fusion maintains stable performance across these settings and degrades gracefully when one modality becomes unavailable, and its features can be compressed from 1 (source: https://arxiv.org/abs/2612.37560v1)
  - 1.5 reported value — CooperTrace's multi-modal multi-agent fusion maintains stable performance across these settings and degrades gracefully when one modality becomes unavailable, and its features can be compressed from 1 (source: https://arxiv.org/abs/2612.37560v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: In this paper, we present CooperTrace, a cooperative, multi-modal, and end-to-end motion prediction framework to explore the feasibility and efficacy of this three-fold combination.; Under a unified protocol that counts the agents each method misses, we find that recent query-centric cooperative systems lose accuracy by discarding explicit coordinates and training without realistic tracker noise.; We further evaluate its cooperative gains under emulated sensor degradation, applied to simulated and real-world sensor data, partner delays, and compressed communication.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
