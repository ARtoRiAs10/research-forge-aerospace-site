# Kinvas: Grounding World Action Models with Kinematic Canvases

- Paper: [2612.44926](https://arxiv.org/abs/2612.44926v1)
- Authors: Weirong Chen, Duncan Frost, Henry Howard-Jenkins, Stefan Popov, Oscar Mañas, Hauke Strasdat, Hanzhi Chen, Lingni Ma, Daniel Cremers, Jakob Julian Engel, Yawar Siddiqui
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

World action models (WAMs) predict future observations alongside the actions that induce them, yet they typically learn joint-to-pixel mappings purely from appearance without explicit 3D spatial grounding. A robot, however, already knows its own kinematics, and its camera parameters can be readily calibrated. We introduce Kinvas-WAM, which exploits this self-knowledge by rendering the robot's geometry and camera viewing rays into image space as a kinematic canvas, predicted jointly with future observations and actions. This canvas bridges action and observation spaces: predicting the wrist-camera canvas visually draws the action in pixels, while decoupling active robot motion from passive scene dynamics. We further introduce agent-centric foveation, dynamically cropping static views around the end-effector to concentrate visual attention on interaction regions. Across different benchmarks, Kinvas-WAM consistently improves over an RGB-only baseline, and is competitive with the state-of-the-art policies.

## Summary (pipeline, original wording)

_No summary generated._
