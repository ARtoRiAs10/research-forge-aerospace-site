# Shape from Radar: Panoramic Point Splatting for 3D Geometry and Novel Views from Rotating mmWave Radar Apertures

- Paper: [2612.37699](https://arxiv.org/abs/2612.37699v1)
- Authors: Adnan Armouti, Rajalakshmi Nandakumar
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #42 · Score: 0.2904
- Topics: Guidance, Navigation & Control, Aerodynamics & CFD

## Abstract

Millimeter-wave radar sees through adverse weather that breaks cameras and LiDAR, but forward-facing deployments view a scene from few angles, record sparse specular returns and cannot resolve geometry. Rotating radar apertures instead record hundreds of 360-degree views. Existing differentiable radar renderers synthesize novel views and geometry but render only real-valued power and ignore the rotating aperture's phase coherence and image formation. Signal processing methods recover geometry but cannot synthesize novel views. We present Panoramic Point Splatting (PPS), a differentiable renderer co-designed for the rotating aperture. We render the complex returns of oriented points through the radar's own image formation and fit their positions, normals and materials to every rotation. As the render follows the radar's acquisition, fitting moves points toward the scatterers that produce the returns, and the radar reconstruction and geometry improve together. To fit hundreds of rotations, PPS splats each point only into the azimuth beams and range bins where focusing makes it compact. On 428 held-out views, PPS reaches a range-azimuth correlation of 0.579, against at most 0.458 for differentiable renderers. On 42 sequences from two radars, its Chamfer distance is 29.0/24.7 cm, against 131.2/132.9 cm for prior renderers and 40.5/37.6 cm for back-projection. Project page: https://shape-from-radar.github.io

## Summary (pipeline, original wording)

- **Problem:** Millimeter-wave radar sees through adverse weather that breaks cameras and LiDAR, but forward-facing deployments view a scene from few angles, record sparse specular returns and cannot resolve geometry.
- **Method:** We present Panoramic Point Splatting (PPS), a differentiable renderer co-designed for the rotating aperture.
- **Key result:** Rotating radar apertures instead record hundreds of 360-degree views.
- **Claimed novelty:** Existing differentiable radar renderers synthesize novel views and geometry but render only real-valued power and ignore the rotating aperture's phase coherence and image formation.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.37699v1
- **Key numbers:**
  - 360 reported value — Rotating radar apertures instead record hundreds of 360-degree views. (source: https://arxiv.org/abs/2612.37699v1)
  - 428 reported value — On 428 held-out views, PPS reaches a range-azimuth correlation of 0.579, against at most 0.458 for differentiable renderers. (source: https://arxiv.org/abs/2612.37699v1)
  - 0.579 reported value — On 428 held-out views, PPS reaches a range-azimuth correlation of 0.579, against at most 0.458 for differentiable renderers. (source: https://arxiv.org/abs/2612.37699v1)
  - 0.458 reported value — On 428 held-out views, PPS reaches a range-azimuth correlation of 0.579, against at most 0.458 for differentiable renderers. (source: https://arxiv.org/abs/2612.37699v1)
  - 42 reported value — On 42 sequences from two radars, its Chamfer distance is 29.0/24.7 cm, against 131.2/132.9 cm for prior renderers and 40.5/37.6 cm for back-projection. (source: https://arxiv.org/abs/2612.37699v1)
  - 29.0 reported value — On 42 sequences from two radars, its Chamfer distance is 29.0/24.7 cm, against 131.2/132.9 cm for prior renderers and 40.5/37.6 cm for back-projection. (source: https://arxiv.org/abs/2612.37699v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: design, deploy
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We present Panoramic Point Splatting (PPS), a differentiable renderer co-designed for the rotating aperture.; We render the complex returns of oriented points through the radar's own image formation and fit their positions, normals and materials to every rotation.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
