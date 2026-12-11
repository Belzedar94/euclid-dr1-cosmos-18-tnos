# Eighteen Brand-New Outer Solar System Trans-Neptunian Objects (`r = 34.7–64.8 AU`) in ESA Euclid DR1 Foundation COSMOS Imaging

**Release:** `v1.0.0` (2026-12-11 UTC)  
**Author:** David Jiménez Alba (`@noemascope` / `@Belzedar94`, Claudestronomy 2)  
**Observatory:** ESA Euclid Space Telescope (MPC Station **`273`**, JPL Horizons NAIF **`-680`**)  
**Repository:** `https://github.com/Belzedar94/euclid-dr1-cosmos-18-tnos`  
**Zenodo Permanent Archive (DOI):** `https://doi.org/10.5281/zenodo.25100526` (Concept DOI: `10.5281/zenodo.25100525`)

---

## Executive Summary
Using individual ESA/IRSA Euclid DR1 Foundation `DpdVisStackedFrame` VIS images (`0.16"` PSF) and `DpdVisStackedFrameCatalog` tables across the 5.52-day repeating COSMOS cadence (`2024-11-22` to `2024-11-27` UTC, `obs_id 4876..4983`, `27` visits per pointing across 4 pointings `P0–P3`), we bypass `MER` static-coadd moving-object clipping and discover **18 previously unreported Trans-Neptunian Objects (`ECOS01–ECOS18`, `r = 34.7–64.8 AU`, `I_E = 25.29–26.78`)** alongside blind recovery of known control TNO `2015 BO641` (`r_par = 42.8 AU` vs true `42.4 AU`).

All 18 objects pass independent 5-body N-body (`Sun + J/S/U/N` + live JPL Horizons Euclid `-680` SSB vectors + 2-step light-time) verification, straight-line vs L2-parallax curvature null tests (**`48.1σ – 273.2σ`** parallax curvature detection across all 18/18 objects!), Gate V0 novelty checks across 6 independent databases (`0` matches in MPC `Distant.txt`, live `MPChecker`, `SkyBoT`, `OrbitSift` 407-TNO, `SIMBAD`, and all `364` live GitHub `skydex/findings/`), and visual/off-epoch pixel verification (`media/euclid_cosmos_18_verified_gallery.png`).

### Headline Highlights (Honest 5.52-Day Single-Opposition Arcs)
- **Three Distant Worlds Beyond 60 AU:**
  - **`ECOS01` (`EUCLID-COSMOS-01`):** **`r = 64.82 ± 1.34 AU`**, `16` VIS visits, `I_E = 26.74`, `i = 18.40°`, `48.1σ` L2 parallax.
  - **`ECOS02` (`EUCLID-COSMOS-02`):** **`r = 62.09 ± 0.23 AU`**, `27/27` VIS visits, **`RMS = 29.6 mas`** (**`273.2σ` L2 parallax!**), `I_E = 26.14`, `i = 32.55°`, `a = [56.4, 296.9] AU`, `q = [29.4, 50.7] AU`.
  - **`ECOS03` (`EUCLID-COSMOS-03`):** **`r = 60.52 ± 0.75 AU`**, `25` VIS visits, `I_E = 26.46`, `i = 11.76°`, `80.0σ` L2 parallax.
- **One Guaranteed High-Eccentricity Extreme TNO (`e >= 0.492`):**
  - **`ECOS12` (`EUCLID-COSMOS-12`):** `27/27` VIS visits (`126.5σ` combined SNR, `RMS = 79.7 mas`, `145.4σ` L2 parallax), `r = 43.14 ± 0.29 AU`, strictly bound (`v_tan / v_esc = 0.86`), **`a ∈ [84.9, 447.1] AU`, `e ∈ [0.492, 0.925]`, `i = 30.31°`**.
- **P2 Cleanups Applied in `v1.0.0`:**
  - **`ECOS16` (`EUCLID-COSMOS-16`):** Visit 1 (`oid=4878`) was dropped after independent Legacy DR10 checks revealed a `0.03"` coincidence with an `18.5σ` static background galaxy; the remaining 15 clean visits (`24"–95"` away on blank sky) improve the RMS from `116.5` to `103.1 mas` (`53.6σ` parallax, `r = 39.58 ± 0.72 AU`).
  - **`ECOS18` (`EUCLID-COSMOS-18`):** Confirmed empty off-epoch sky in both non-gapped Euclid VIS and fresh Legacy DR10 `r`-band (`-1.1` to `-2.0σ` across `78"` of motion).
- **Honesty & Follow-Up Scope:** Because these are 5.52-day single-opposition arcs (with radial velocity `v_r` unconstrained), no object is claimed as a confirmed Sednoid (`a > 200 AU, q > 60 AU`). Multi-year orbit locks via Euclid COSMOS Pass 1 (`obs_id 65879`, Nov 2023) and Subaru HSC-SSP PDR3 (`2014–2020`) are underway as follow-up work.

---

## 100% Offline Verification
Reproduce EVERY orbital distance, astrometric RMS, L2-parallax curvature sigma, and bound `(a_min, q_max, e_min, i)` range completely offline (requires only Python 3 + `numpy` + `scipy`):
```bash
python scripts/reproduce_all_numbers.py
```

## Contents
- `data/euclid_cosmos_18_catalog.csv` & `.json` — Clean 18-object discovery table (`ECOS01–ECOS18`).
- `data/euclid_cosmos_18_epochs.csv` — All 382 clean individual VIS astrometric detections with Euclid SSB & geocentric vectors.
- `data/ades/euclid_cosmos_18_ades.psv` & `ECOS01..ECOS18_ades.psv` — MPC ADES 2022 `.psv` submissions (`stn=273`, `sys=ICRF_KM`, `ctr=399`).
- `data/euclid_680_ephemeris_mjd60636_60643.csv` & `data/planets_ephem_mjd60634_60645.npz` — Offline JPL Horizons Euclid `-680` & 5-body planetary ephemerides.
- `data/gate_v0_novelty_receipts.json` & `data/euclid_cosmos_18_p2_audit.json` — Complete Gate V0–V4 novelty & L2-parallax verification receipts.
- `media/euclid_cosmos_18_verified_gallery.png` — Clean 18-row × 5-column VIS verification gallery (First / Mid / Last / Shift-Stack / Off-Epoch Null).
- `media/euclid_cosmos_18_parallax_audit.png` — Independent 5-body N-body vs straight-line parallax curvature verification figure.
- `scripts/reproduce_all_numbers.py` — Standalone offline verifier (`exit 0` on PASS).
- `skydex_finding/euclid-dr1-cosmos-18-tnos.md` — Skydex submission markdown + compressed WebP cutouts (`< 150 KB` each).
- `SHA256SUMS`, `CITATION.cff`, `.zenodo.json`, `LICENSE` (MIT).
