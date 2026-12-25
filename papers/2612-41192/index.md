# One-shot contact-rich manipulation via keypoint-anchored retargeting

- Paper: [2612.41192](https://arxiv.org/abs/2612.41192v1)
- Authors: Xinjian Deng, Jianhua Liu, Haozhe Wang, Huishi Huang, Hao Gong, Marcelo H. Ang
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Retargeting a demonstrated manipulation skill to a new scene requires millimeter-level precision even though the object's appearance, scale and pose have all changed - the situation of one-shot robot programming on short-batch lines, where a fixture is rebuilt every few days and no data budget exists to retrain a policy. We present a retargeting method that consumes one demonstration and trains nothing. It separates what is visually ambiguous from what is computable: a vision-language model answers a few multiple-choice questions - chiefly, which two of the points marked on the image are the object's axial endpoints - and once those answers are fixed, the object's six-degree-of-freedom pose follows in closed form from four keypoints built from the segmentation mask and depth image. A bounded registration refines the pose and admittance control absorbs the residual contact error. On a five-task simulation benchmark the pipeline succeeds in 81% of 300 trials given correct discrete answers, and in 68% with the open model Qwen3-VL-32B answering them, against 45% for a mark-based and 23% for a constraint-writing baseline on the same scenes; on a second model family the lead over the mark-based baseline disappears, so it is a property of the model as much as of the interface. On a physical UR3 arm the pipeline completes 34 of 50 rollouts across five contact-rich tasks. Because success rests on a handful of countable answers, a deployment can be checked in advance: about 60 offline queries per task separated the two models tested before any rollout.

## Summary (pipeline, original wording)

_No summary generated._
