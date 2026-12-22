# REARVIEW: A Memory-Augmented World-Action Model with Key-Moment Lookahead for Humanoid Whole-Body Manipulation

- Paper: [2612.35153](https://arxiv.org/abs/2612.35153v1)
- Authors: Xinyuan Lv, Zhen Zhao, Bowei Zhang, Shuanghao Bai, Xinhua Wang, Shufang Zhang, Jian Tang, Lei Sun, Zhengping Che
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #50 · Score: 0.2817
- Topics: Guidance, Navigation & Control

## Abstract

World-action models (WAMs) generate robot actions from predictions of how a scene will evolve. Most WAMs condition on only a short window of recent frames, which is insufficient for long-horizon humanoid whole-body manipulation. As a humanoid turns its torso, task-relevant cues leave the head-camera view, and similar views recur at different task stages. Retaining the full history is impractical, as context length and latency grow with the episode, and conditioning on every predicted future frame is costly and largely redundant. Yet the next action usually depends on only a few past events and on the next key moment of the task. We therefore propose REARVIEW, a humanoid WAM that learns to construct a fixed-size context for action generation. For the past, a streaming memory with a fixed number of slots updates a slot only when new content is routed to it and a learned gate accepts the write, so early events persist at a constant memory size. For the future, REARVIEW selects one key moment from the world model's prediction and feeds its latent frame to the policy without decoding it. Both selections are learned from the action loss, without relevance annotations. Because the selected moment changes slowly within a task stage, the world model can run asynchronously at a lower rate without stalling control. Experiments on a suite of humanoid tasks show that REARVIEW improves the average stage-completion score by 24.3 points over the strongest baseline.

## Summary (pipeline, original wording)

- **Problem:** World-action models (WAMs) generate robot actions from predictions of how a scene will evolve.
- **Method:** Most WAMs condition on only a short window of recent frames, which is insufficient for long-horizon humanoid whole-body manipulation.
- **Key result:** Experiments on a suite of humanoid tasks show that REARVIEW improves the average stage-completion score by 24.3 points over the strongest baseline.
- **Claimed novelty:** For the past, a streaming memory with a fixed number of slots updates a slot only when new content is routed to it and a learned gate accepts the write, so early events persist at a constant memory size.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.35153v1
- **Key numbers:**
  - 24.3 reported value — Experiments on a suite of humanoid tasks show that REARVIEW improves the average stage-completion score by 24.3 points over the strongest baseline. (source: https://arxiv.org/abs/2612.35153v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: control, practical, prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Yet the next action usually depends on only a few past events and on the next key moment of the task.; We therefore propose REARVIEW, a humanoid WAM that learns to construct a fixed-size context for action generation.; Experiments on a suite of humanoid tasks show that REARVIEW improves the average stage-completion score by 24.3 points over the strongest baseline.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
