# Empirical Chromaticity Templates for Gaia DR4 Epoch Astrometry: Calibration, Binary-Orbit Validation, and Software

- Paper: [2612.46865](https://arxiv.org/abs/2612.46865v1)
- Authors: You Wu, Jiao Li, Chao Liu
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #33 · Score: 0.3305
- Topics: Aerodynamics & CFD, Orbital Mechanics, Guidance, Navigation & Control

## Abstract

In Gaia Data Release 4 epoch astrometry, extreme-color stars show time-evolving, sign-reversing along-scan offsets of 100-230 $μ$as between the two fields of view, whereas AFGK controls stay flat (4.40 $μ$as rms). Shared within each transit yet varying across $\sim 62$ d calibration granules, they escape transit-error rescaling and resist static-color fits. Because DR4 binary models omit them, these offsets degrade orbits and distort goodness-of-fit ($\mathrm{gof}$) selection: at $13 \le G < 16$, $\mathrm{gof} < 4$ rejects 38.8% of M-dwarf and 55.9% of hot-subdwarf orbits versus 2.4% for AFGK binaries. From all-sky samples of 3448 M-dwarf and 2805 extreme-blue single stars, we build two 32-granule templates linear in reception-time phase and effective wavenumber $ν_{\mathrm{eff}}$. Applied without per-star free parameters to sky-disjoint holdouts, both beat uncorrected and static-color fits, cutting median rms by 28% for M-dwarf binaries (34% at $G < 13$) and 11% for extreme-blue singles (halving median $\mathrm{gof}$). Across 133 official-mask in-domain binaries, subtraction reduces median orbital rms and uncertainties by 14%-16%, more than halves median $\mathrm{gof}$, and rescues most $\mathrm{gof} \ge 4$ rejections without hiding anomalies. In 150 $μ$as bright-star injections ($G \le 14.5$), template subtraction lowers median fractional semimajor-axis error from 16.6% to 11.7% for M dwarfs and from 23.0% to 14.2% for extreme-blue stars while curbing spurious eccentricity. We release both templates, refitted M-dwarf and extreme-blue binary catalogs, a reproducibility archive, and the MIT-licensed gaia_chromaticity (v1.0.1) package as a chromaticity-corrected baseline for binary orbits and sub-milliarcsecond companion searches.

## Summary (pipeline, original wording)

- **Problem:** In Gaia Data Release 4 epoch astrometry, extreme-color stars show time-evolving, sign-reversing along-scan offsets of 100-230 $μ$as between the two fields of view, whereas AFGK controls stay flat (4.40 $μ$as rms).
- **Method:** Shared within each transit yet varying across $\sim 62$ d calibration granules, they escape transit-error rescaling and resist static-color fits.
- **Key result:** In Gaia Data Release 4 epoch astrometry, extreme-color stars show time-evolving, sign-reversing along-scan offsets of 100-230 $μ$as between the two fields of view, whereas AFGK controls stay flat (4.40 $μ$as rms).
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** $as between the two fields of view, whereas AFGK controls stay flat (4.40$; $as rms). Shared within each transit yet varying across$; $\mathrm{gof}$
- **Source:** https://arxiv.org/abs/2612.46865v1
- **Key numbers:**
  - 100 reported value — In Gaia Data Release 4 epoch astrometry, extreme-color stars show time-evolving, sign-reversing along-scan offsets of 100-230 $μ$as between the two fields of view, whereas AFGK controls stay flat (4.4 (source: https://arxiv.org/abs/2612.46865v1)
  - 230 reported value — In Gaia Data Release 4 epoch astrometry, extreme-color stars show time-evolving, sign-reversing along-scan offsets of 100-230 $μ$as between the two fields of view, whereas AFGK controls stay flat (4.4 (source: https://arxiv.org/abs/2612.46865v1)
  - 4.4 reported value — In Gaia Data Release 4 epoch astrometry, extreme-color stars show time-evolving, sign-reversing along-scan offsets of 100-230 $μ$as between the two fields of view, whereas AFGK controls stay flat (4.4 (source: https://arxiv.org/abs/2612.46865v1)
  - 62 reported value — Shared within each transit yet varying across $\sim 62$ d calibration granules, they escape transit-error rescaling and resist static-color fits. (source: https://arxiv.org/abs/2612.46865v1)
  - 13 reported value — Because DR4 binary models omit them, these offsets degrade orbits and distort goodness-of-fit ($\mathrm{gof}$) selection: at $13 \le G < 16$, $\mathrm{gof} < 4$ rejects 38.8% of M-dwarf and 55.9% of h (source: https://arxiv.org/abs/2612.46865v1)
  - 16 reported value — Because DR4 binary models omit them, these offsets degrade orbits and distort goodness-of-fit ($\mathrm{gof}$) selection: at $13 \le G < 16$, $\mathrm{gof} < 4$ rejects 38.8% of M-dwarf and 55.9% of h (source: https://arxiv.org/abs/2612.46865v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: practical cues: control
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: From all-sky samples of 3448 M-dwarf and 2805 extreme-blue single stars, we build two 32-granule templates linear in reception-time phase and effective wavenumber $ν_{\mathrm{eff}}$.; Applied without per-star free parameters to sky-disjoint holdouts, both beat uncorrected and static-color fits, cutting median rms by 28% for M-dwarf binaries (34% at $G < 13$) and 11% for extreme-blue singles (halving m; Across 133 official-mask in-domain binaries, subtraction reduces median orbital rms and uncertainties by 14%-16%, more than halves median $\mathrm{gof}$, and rescues most $\mathrm{gof} \ge 4$ rejections without hiding an; We release both templates, refitted M-dwarf and extreme-blue binary catalogs, a reproducibility archive, and the MIT-licensed gaia_chromaticity (v1.0.1) package as a chromaticity-corrected baseline for binary orbits and 
- Inputs: paper abstract and metadata; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
