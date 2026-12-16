![Telescope case study overview](figures/preview.svg)

# Ritchey–Chrétien Cassegrain Telescope Design

**Undergraduate design project · Gaziantep University · December 2025**

## Project overview and objectives

I modelled a compact astronomical imaging system in Ansys Zemax OpticStudio. The nominal targets were a 1,500 mm effective focal length (EFL) and f/15, with image quality evaluated over the documented field positions. This is a simulation study, not a telescope build or a measured performance report.

## Theoretical background and specifications

The first-order starting point was a folded Cassegrain arrangement with hyperbolic primary and secondary mirrors. The archived sequential model also shows powered refractive interfaces, so the results below refer to that model, not to an idealised mirror-only prescription.

| Parameter | Documented model |
|---|---|
| Effective focal length | 1,500 mm |
| Entrance pupil diameter | 100 mm |
| Nominal focal ratio | f/15 (reported working f-number: 14.9996) |
| Sampled spot-diagram fields | 0°, +0.5°, −0.5° |
| Model wavelengths | 0.4861, 0.5876 and 0.6563 µm |
| Distortion target | Maximum magnitude of 1% for the F–tan(θ) convention |

## Methodology and tools

1. Start from a two-mirror first-order layout and define aperture, field and wavelength settings.
2. Trace rays in Ansys Zemax OpticStudio (sequential mode) and refine surface parameters with a merit function.
3. Compare nominal image quality using spot diagrams, MTF, PSF, OPD, RMS wavefront error and aberration plots.
4. Estimate image sampling using the proposed detector pitch. Numerical sampling does not demonstrate camera integration.

## Results and discussion

| Quantity | Recorded value or conclusion |
|---|---|
| RMS geometric spot radius at 0°, +0.5°, −0.5° | 0.049, 0.167, 0.167 µm respectively |
| Example polychromatic MTF cursor point | 0.2962 at 53.96 cycles/mm in the archived view; not a field-wide specification |
| Maximum F–tan(θ) distortion magnitude | 1.3226%; the 1% target was not met |
| Analytical sampling with proposed 3.76 µm pixels | ≈0.517 arcsec/pixel at 1,500 mm EFL; no detector measurement |

The geometric spot radii do not replace diffraction-based PSF or MTF. The reported results do not establish delivered performance under fabrication, alignment, thermal or on-sky conditions.

![Geometric RMS spot radii by field](figures/rms-spot.svg)

## Conclusion

The model met the nominal EFL and focal-ratio targets. Distortion remained above the design limit. Next steps are to resolve the back-focus reference, validate the model across its usable field and assess tolerance and alignment sensitivity before predicting as-built performance.

## References and supporting files

- [Model interpretation and limitations](documentation/model-notes.md)
- [Simulation workflow and availability](simulations/README.md)
- [Recorded and derived results (CSV)](results/nominal-results.csv)
- [Source and figure notes](references/sources.md)
