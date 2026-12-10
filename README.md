# Kai (`TIC 37442154`) & Biel (`TIC 364028341`) — Two Unreported TESS Transit Candidates in Wide Stellar Pairs

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25043303.svg)](https://doi.org/10.5281/zenodo.25043303) [![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**Author:** David Jiménez Alba (`@noemascope` / `@Belzedar94`), Independent Researcher, Spain  
**AI Disclosure:** Developed with AI assistance (Claude / Gemini / Google Antigravity) for archival queries, pipeline scripting, and adversarial vetting; all key reductions and statistics are 100% independently reproducible offline.

## Discovery Summary
Two previously uncataloged TESS planet transit candidates (**0 TOIs, 0 CTOIs, 0 Gaia DR4 Exoplanet candidates, 0 ExoMiner++ hits**) hidden inside wide visual stellar pairs that blend inside a single `21"` TESS pixel:
- **Kai (`TIC 37442154` / `HATS600-018` / `Gaia DR4 2898028981116021376`, `14.36"` twin pair):** `P = 3.099665 +/- 0.000004 d`, **57/57** held-out TESS transit windows recovered (`6080 ppm`), localized to `TIC 37442154` by resolved ZTF photometry (`0.98 +/- 0.22%`, 1,173 matched exposures), and supported by **22 raw archival ESO FEROS spectra** yielding **`K = +83.2 +/- 18.5 m/s` (`4.51σ`, `p=0.00030`, consistent in both red and blue orders -> `~0.61-0.64 M_Jup`)**. Candidate status is strictly maintained due to a `+202 +/- 73 m/s` chromatic shift on two Dec 2017 visits.
- **Biel (`TIC 364028341` / `Gaia DR4 4551022839491104384`, `6.41"` pair):** `P = 4.687300 +/- 0.000010 d`, **8/8** held-out TESS transit windows recovered (`3351 ppm`), 6 Gaia DR4 dips favoring `TIC 364028341`, and **68 flat Gaia DR4 RVs** (`M_95 < 4.47 M_Jup` circular).

- **Zenodo Archive (Version DOI):** https://doi.org/10.5281/zenodo.25043303 (Concept DOI: https://doi.org/10.5281/zenodo.25043302)
- **Skydex:** https://skydex.org/tic-37442154-kai-biel
- **Offline verification:** `python3 scripts/reproduce_all_numbers.py`

![Adversarial Refereeing Checks](referee_bundle/ADVERSARIAL_REFEREE_TESTS.png)
