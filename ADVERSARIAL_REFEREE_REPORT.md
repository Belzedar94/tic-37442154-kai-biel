# Independent Adversarial Refereeing Report — Kai (`TIC 37442154`) & Biel (`TIC 364028341`)

**Author:** David Jiménez Alba (`@noemascope` / `@Belzedar94`)  
**Date:** 2026-12-10  
**Offline verifier:** `python3 scripts/reproduce_all_numbers.py`

| Check | Hypothesis Tested | Result | Quantitative Proof |
|---|---|---|---|
| **K1** | Are the TESS dips real out-of-sample? | **PASS** | From Gaia DR4 + 1 TESS sector each, **57/57** held-out TESS windows for Kai (`P=3.099665 d`) and **8/8** for Biel (`P=4.687300 d`) show positive flux deficits (`20.3σ` & `36.2σ` vs `<=2.88σ` across 201 phase shifts). |
| **K2** | Do archival ESO FEROS spectra show reflex orbital motion on Kai? | **PASS (WITH CAVEAT)** | 22 raw FEROS spectra (`HATS600-018`) independently re-reduced with simultaneous ThAr+Ne drift correction give **`K = +83.2 +/- 18.5 m/s` (`4.51σ`, perm `p=0.00030`)**, consistent across **red (`+86.1 +/- 19.6 m/s`, `4.4σ`) and blue (`+80.9 +/- 28.4 m/s`, `2.9σ`) orders**, implying `~0.61-0.64 M_Jup`. **Caveat:** Dec 2017 shows a `+202 +/- 73 m/s` red-vs-blue shift in 2 visits, so Kai stays a strong **planet candidate** pending 2 quadrature spectra. |
| **H1** | Which star in the blended TESS pixel actually transits? | **PASS** | ZTF matched-exposure photometry resolves Kai (`14.36"` pair) with `0.98 +/- 0.22%` depth over 9 cycles (1,173 exposures). For Biel (`6.41"` pair), Gaia DR4 resolves 6 dips favoring `TIC 364028341` (4 contributed to selection; ZTF unrecovered). |
| **B1** | Could Biel be an obvious stellar binary? | **PASS (OPEN)** | 68 Gaia DR4 epoch RVs are flat (`K = -0.344 +/- 0.320 km/s`, `RUWE=1.000`), capping a circular edge-on companion at `M_95 < 4.47 M_Jup`. An unresolved faint blended EB still requires high-res spectroscopy/AO to rule out. |
| **N1** | Catalog & novelty audit (2026-12-10) | **CLEAR** | **0** TESS TOIs, **0** CTOIs, **0** ExoMiner++ hits, **0** of 9,595 Gaia DR4 exoplanet candidates, **0** NASA Exoplanet Archive entries, **0** SIMBAD objects within 30", **0/81** Skydex findings. |
