# TaskJev: Streaming Execution Monitoring for Hierarchical Robotic Agents

- Paper: [2612.50648](https://arxiv.org/abs/2612.50648v1)
- Authors: Jingqiu Wu, Lei Yao, Yirui Zhou, Lap-Pui Chau, Yi Wang
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Hierarchical robotic agents typically monitor execution progress by periodically querying a vision-language model (VLM). However, this paradigm frequently blocks the agent loop, incurs high API costs, and suffers from limited recognition accuracy. To address this limitation, we present TaskJev, a streaming verifier that scores continued execution, subgoal completion, and failure intervention from visual history. Trained on existing robotic manipulation datasets, TaskJev learns when to intervene and reliably distinguishes among the predefined states (Wait, Success, and Failure). For long-context efficiency, it retains recent details in a bounded attention window while recurrently compressing earlier states. We integrate TaskJev into a robotic agent and validate its reliability in closed-loop execution. Across three simulation benchmarks, TaskJev improves task performance and reduces VLM calls relative to periodic monitoring. As history grows, scoring latency stays nearly constant without notable score degradation. On an AgileX Piper arm, TaskJev achieves a 58.3% relative improvement in success rate over periodic VLM monitoring while reducing completion time and VLM calls.

## Summary (pipeline, original wording)

_No summary generated._
