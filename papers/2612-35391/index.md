# Touch Has Memory: Learning Shared Response Models for Few-Shot Calibration of Soft Tactile Sensors

- Paper: [2612.35391](https://arxiv.org/abs/2612.35391v1)
- Authors: Gongbo Yang, Saeid Soltanian, Amir Servati, Peyman Servati
- Published: 2026-12-21 · Venue: ICLR 2027
- Citations: 0 (0 influential)
- Rank: #38 · Score: 0.2848
- Topics: Guidance, Navigation & Control

## Abstract

Maintaining accurate force estimation continuously after calibration is challenging for soft tactile sensors, whose responses vary across sensors and depend on loading history. For large-scale manufacturing, the challenge is to capture these history-dependent responses with expressive models while keeping local calibration effort low. We present a few-shot calibration framework that separates shared response modeling from local output calibration. We use four response models: static, path-dependent, temporal relaxation, and hysteresis. Each predicts normal contact force through a compact neural readout. We train the models independently on source recordings, using initial segments for calibration and later segments to optimize force prediction. At each new sensing location, we freeze the models and use a few initial force references to calibrate their output combination. After calibration, all model and calibration parameters remain fixed, while local memory states update causally from the incoming electrical data stream, enabling force estimation without further force references. We evaluate the framework at twelve sensing locations across three tactile sensor arrays excluded from training, each containing 48 sensing elements. With three fitting references selected by force, our framework achieves an overall RMSE of 0.383 N under full-window calibration, outperforming the evaluated external baselines. These results suggest that shared response models can support accurate force estimation under changing loading conditions while limiting local learning to output calibration.

## Summary (pipeline, original wording)

- **Problem:** For large-scale manufacturing, the challenge is to capture these history-dependent responses with expressive models while keeping local calibration effort low.
- **Method:** We present a few-shot calibration framework that separates shared response modeling from local output calibration.
- **Key result:** We evaluate the framework at twelve sensing locations across three tactile sensor arrays excluded from training, each containing 48 sensing elements.
- **Claimed novelty:** At each new sensing location, we freeze the models and use a few initial force references to calibrate their output combination.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** After calibration, all model and calibration parameters remain fixed, while local memory states update causally from the incoming electrical data stream, enabling force estimation without further force references.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.35391v1
- **Key numbers:**
  - 48 reported value — We evaluate the framework at twelve sensing locations across three tactile sensor arrays excluded from training, each containing 48 sensing elements. (source: https://arxiv.org/abs/2612.35391v1)
  - 0.383 reported value — With three fitting references selected by force, our framework achieves an overall RMSE of 0.383 N under full-window calibration, outperforming the evaluated external baselines. (source: https://arxiv.org/abs/2612.35391v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: prediction
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: We present a few-shot calibration framework that separates shared response modeling from local output calibration.; We use four response models: static, path-dependent, temporal relaxation, and hysteresis.; We train the models independently on source recordings, using initial segments for calibration and later segments to optimize force prediction.; At each new sensing location, we freeze the models and use a few initial force references to calibrate their output combination.; We evaluate the framework at twelve sensing locations across three tactile sensor arrays excluded from training, each containing 48 sensing elements.; With three fitting references selected by force, our framework achieves an overall RMSE of 0.383 N under full-window calibration, outperforming the evaluated external baselines.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
