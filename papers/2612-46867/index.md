# A Data Processing Method for AIMS Imaging FTIR

- Paper: [2612.46867](https://arxiv.org/abs/2612.46867v1)
- Authors: Jin-Liang Wang, Shou-Lin Wei, Xian-Yong Bai, Jia-Wei He, Zi-Yao Hu, Xiao Yang, Yu-Yang Ye, Zhe-Han Zheng, Yuan-Yong Deng, Kai-Fan Ji, Lian-Wei Zhao
- Published: 2026-12-29 · Venue: RAA 27 (2027) 034008
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

The Mg I 12.32 $μ$m line is a powerful diagnostic for solar magnetic fields owing to its strong Zeeman sensitivity and well-resolved triplet structure. The Accurate Infrared Magnetic field Measurements of the Sun (AIMS) facility observes this line with an imaging Fourier transform infrared spectrometer (FTIR), which records interferograms simultaneously from 128 detector elements and enables spatially resolved solar spectral reconstruction. This spatially resolved observing capability provides spectral information at different detector positions, but also introduces detector-element-dependent and spectral-dependent non-uniformities that can affect spectral consistency. We present a dedicated data-processing method for AIMS imaging FTIR observations. The method includes interferogram apodization, Fourier transformation, spectral extraction around the Mg I 12.32 $μ$m line, flat-field-based correction of detector-element-dependent and spectral-dependent non-uniformities, spectral curvature correction, and optional suppression of residual structured patterns. GPU acceleration is applied to the Fourier transformation step, which is the main computational bottleneck for large interferogram datasets. Application of the proposed method to AIMS observations shows that the reconstructed spectra preserve the characteristic Zeeman triplet structure and remain consistent across detector elements. The method is applicable to both sit-and-stare and raster scan observations obtained by AIMS. For raster scan observations, it enables coherent reconstruction of spectral--spatial data cubes in which sunspot umbrae and penumbrae are clearly resolved. These results provide a reliable basis for subsequent quantitative magnetic-field diagnostics.

## Summary (pipeline, original wording)

_No summary generated._
