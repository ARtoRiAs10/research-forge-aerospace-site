# Generalisation of monocular altitude estimation from nadir UAV images across flight sessions: an evaluation with laser rangefinder labels

- Paper: [2612.47123](https://arxiv.org/abs/2612.47123v1)
- Authors: Ahmet Ertuğrul Arık
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #52 · Score: 0.3039
- Topics: UAV & Autonomy, Aerodynamics & CFD

## Abstract

A single nadir image could give an unmanned aerial vehicle its height above the surface, but published accuracies mostly come from the flights used for training. We collected 20,640 images in 18 flight sessions over Cappadocia, Türkiye, labelled them with the on-board laser rangefinder and tested a vision transformer on sessions excluded from training. At new places in familiar sessions its mean absolute percentage error is 7.4%, against 47.8% for a constant set to the training median. On eight unseen sessions near 300 m the error is 9.5-11.1% and the constant is better (7.5-8.0%); adding three of them to training lowers the error on the other five to 8.1%, still above the constant. With two sessions spanning 66-569 m held out, the model reaches 10.0% and 16.4%, the constant 43.3% and 51.8%. Images convey coarse height to new flights, but a scale error that varies between flights prevents finer estimates.

## Summary (pipeline, original wording)

- **Problem:** A single nadir image could give an unmanned aerial vehicle its height above the surface, but published accuracies mostly come from the flights used for training.
- **Method:** We collected 20,640 images in 18 flight sessions over Cappadocia, Türkiye, labelled them with the on-board laser rangefinder and tested a vision transformer on sessions excluded from training.
- **Key result:** We collected 20,640 images in 18 flight sessions over Cappadocia, Türkiye, labelled them with the on-board laser rangefinder and tested a vision transformer on sessions excluded from training.
- **Claimed novelty:** At new places in familiar sessions its mean absolute percentage error is 7.4%, against 47.8% for a constant set to the training median.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.47123v1
- **Key numbers:**
  - 20 reported value — We collected 20,640 images in 18 flight sessions over Cappadocia, Türkiye, labelled them with the on-board laser rangefinder and tested a vision transformer on sessions excluded from training. (source: https://arxiv.org/abs/2612.47123v1)
  - 640 reported value — We collected 20,640 images in 18 flight sessions over Cappadocia, Türkiye, labelled them with the on-board laser rangefinder and tested a vision transformer on sessions excluded from training. (source: https://arxiv.org/abs/2612.47123v1)
  - 18 reported value — We collected 20,640 images in 18 flight sessions over Cappadocia, Türkiye, labelled them with the on-board laser rangefinder and tested a vision transformer on sessions excluded from training. (source: https://arxiv.org/abs/2612.47123v1)
  - 7.4 reported value (%) — At new places in familiar sessions its mean absolute percentage error is 7.4%, against 47.8% for a constant set to the training median. (source: https://arxiv.org/abs/2612.47123v1)
  - 47.8 reported value (%) — At new places in familiar sessions its mean absolute percentage error is 7.4%, against 47.8% for a constant set to the training median. (source: https://arxiv.org/abs/2612.47123v1)
  - 300 reported value — On eight unseen sessions near 300 m the error is 9.5-11.1% and the constant is better (7.5-8.0%); adding three of them to training lowers the error on the other five to 8.1%, still above the constant. (source: https://arxiv.org/abs/2612.47123v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 2/5 — baseline: potential for adaptation is plausible but unverified
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We collected 20,640 images in 18 flight sessions over Cappadocia, Türkiye, labelled them with the on-board laser rangefinder and tested a vision transformer on sessions excluded from training.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
