# LightCurve-aware Atmospheric Retrieval (LiCAR) I. Test on JWST NIRSpec observations of WASP-39b

- Paper: [2612.48964](https://arxiv.org/abs/2612.48964v1)
- Authors: D. Srivastava, A. Niedzielski, Q. Changeat
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Usually, exoplanet atmospheric retrievals fit a transmission spectrum, which is reduced from the lightcurves channel by channel, with independent depth uncertainties. Such a reduction hides the effect of systematics shared between channels in James Webb Space Telescope data. We present LightCurve-aware Atmospheric Retrieval (LiCAR), which fits an atmospheric model directly to the spectroscopic lightcurves. LiCAR samples the atmosphere together with the transit times, depth offsets, and instrumental trends, along with a suitable model of the shared noise. We tested the retrieved uncertainties on simulated Near Infrared Spectrograph (NIRSpec) G395H lightcurves with known shared noise, and applied LiCAR and a traditional two-step analysis to NIRSpec G395H, PRISM, and G140H transits of WASP-39b. When the noise covariance is known, traditional fitting of the spectrum or of the lightcurves with LiCAR constrains the atmosphere equally well. When shared noise is treated as independent, both approaches underestimate their uncertainties, but the two-step analysis more severely, and this cannot be discerned from the fit to the spectrum. A common-mode template or a Gaussian process with the same amplitude in every channel does not correct for this shared noise, but one whose amplitude is learned for each channel brings the uncertainties close to the correct values. From the G395H data alone, LiCAR finds the same atmosphere for every noise treatment, whereas the two-step analysis also allows a second solution, looking almost the same in the spectrum, with about a hundred times less water. Adding the G140H and PRISM data removes the second solution, and both analyses agree. LiCAR helps to show that fitting the lightcurves directly matters most when the noise is shared between channels and the spectrum alone allows more than one solution of the atmosphere.

## Summary (pipeline, original wording)

_No summary generated._
