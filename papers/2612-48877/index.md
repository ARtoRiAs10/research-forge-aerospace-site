# Who Decides the Next Move? Phase-Aware Decision Allocation for Efficient Robot-Use Agents

- Paper: [2612.48877](https://arxiv.org/abs/2612.48877v1)
- Authors: Jinghong Xu, Shengdong Du, Xiuwen Yi, Jie Hu, Yan Yang, Tianrui Li
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Robot-use agents often consult a vision-language model (VLM) for successive motion adjustments even when local feedback suffices. We observe that the need for semantic reasoning varies across action phases, while similar geometric decisions recur across tasks. We introduce PhaseRUA, a phase-aware decision allocation framework that determines when the VLM should intervene and what it needs to decide. The VLM generates an action phase plan online from the instruction and scene observations. Phase objectives and tool constraints focus its reasoning on the current operation. PhaseRUA delegates motion corrections to local controllers and returns control to the VLM at critical decisions, such as whether to release an object. We further decouple task interpretation from local manipulation by learning reusable language-free manipulation skills. Once the VLM selects a target region, each skill can make successive geometric decisions in a single invocation using visual and proprioceptive feedback. We train both skills exclusively on randomized synthetic scenes generated independently of the evaluation tasks. No component of PhaseRUA requires downstream training or fine-tuning. Experimental results demonstrate that PhaseRUA reduces both the frequency of VLM invocations and the reasoning overhead per invocation, substantially improving execution efficiency while maintaining a high task success rate.

## Summary (pipeline, original wording)

_No summary generated._
