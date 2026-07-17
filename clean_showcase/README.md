# Sentinel-1 SAR change detection — industrial site monitoring

A focused proof-of-capability: detecting and quantifying surface change at a
large open-pit industrial site from Sentinel-1 C-band SAR, end-to-end on live
satellite data. Demonstrates the full workflow — preprocessing, AOI definition,
statistically-tested change detection, and an honest volumetric error analysis.

## What this demonstrates

**Live data, not a static demo.** The pipeline queries the Sentinel-1 archive at
runtime and processes radiometrically terrain-corrected γ⁰ over the site. The
analysis fixes a single orbit track so viewing geometry stays constant across
the stack, then Lee-filters each scene before analysis.

**Backscatter time series + tested change detection.** A per-acquisition VV
backscatter series over the area of interest, with pairwise change in dB and %
linear power, and a significance test based on the robust temporal noise of the
series (not a naive percentage threshold). Significant events are flagged with a
z-score.

![Backscatter change](figures/change_detection.png)

**SAR backscatter chips** per acquisition, showing resolved terrain structure
(benched walls acting as corner reflectors around a low-return void):

![Backscatter chips](figures/backscatter_chips.png)

**Honest volumetric analysis.** The hardest part of industrial site monitoring is
turning a surface-change signal into a volume. C-band backscatter responds to
roughness, moisture and geometry — not height — so tonnage is fundamentally a
height-limited estimate. A full error budget (analytic + Monte Carlo) shows
height dominates the uncertainty (~60% of variance); even with a perfect height
the error floor is ~24%, and it rises steeply as height is merely estimated:

![Volumetric sensitivity](figures/volumetric_sensitivity.png)

The honest conclusion: backscatter delivers a robust *directional activity*
signal; a defensible tonnage requires an external height source (e.g. spaceborne
altimetry or a stereo DEM), with errors propagated and stated — not a confident
point figure.

## Approach (high level)

- Single-track selection for constant geometry; analysis-ready terrain-corrected γ⁰.
- Lee speckle filtering before aggregation.
- AOI grounded in optical imagery, not coordinates alone.
- Change detection with a justified, statistically-tested significance threshold.
- Volumetric estimate framed honestly with a full propagated error budget.
- Retrospective validation designed against publicly-reported operational figures.

## Stack
Python · Sentinel-1 / Sentinel-2 · STAC · numpy / scipy / pandas · matplotlib

---

*Capability showcase demonstrating SAR change-detection methodology. Method
narrative only; not a turnkey pipeline.*
