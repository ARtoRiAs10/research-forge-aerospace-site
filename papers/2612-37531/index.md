# PER: Learning Active Perception for Bimanual Manipulation via Role and Viewpoint Prediction

- Paper: [2612.37531](https://arxiv.org/abs/2612.37531v1)
- Authors: Wenjiang Xu, Yanan Hao, Pengfei Yi, Yingjie Ma, Wanting Li
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Vision--language--action (VLA) policies predict robot actions from visual feedback and language instructions. On common bimanual robot platforms, task-relevant regions often occupy few pixels in the distant head-camera view. As the arms move, these regions can also become occluded or fall outside the wrist cameras' fields of view. We propose PER, a bimanual VLA framework that integrates active perception and manipulation. During single-arm manipulation, PER assigns the other arm to observation so that its wrist camera follows the manipulating gripper and provides close-up views of task-relevant regions, while both arms can manipulate together when the task requires it. A Perception Expert predicts each arm's role and five-dimensional relative viewpoint for each step of an action chunk, with the viewpoint specifying the observing camera's position and viewing direction relative to the manipulating gripper. Conditioned on these per-step role and viewpoint predictions, an Action Expert jointly generates both arms' trajectories. PER achieves the highest mean success rate in both simulation and real-world experiments. These results, together with our ablation studies, demonstrate the benefits of explicitly modeling arm roles and relative viewpoints for bimanual manipulation.

## Summary (pipeline, original wording)

_No summary generated._
