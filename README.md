# Dust and the day–night surface temperature range on Mars and Earth

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25161882.svg)](https://doi.org/10.5281/zenodo.25161882)
Code, derived data, result tables and figures for the research letter

> Sarder, S. R. (2027). *Dust Narrows the Day–Night Surface Temperature Range by a Similar Fraction on Mars and Earth: The 2018 Martian Global Dust Storm and the June 2020 Saharan Dust Outbreak.* Earth and Space Science (submitted).

Archived version: https://doi.org/10.5281/zenodo.25161882 (all versions); v1.0.0 used in the paper: https://doi.org/10.5281/zenodo.25161883

## What the study does

For each grid cell, the daily day–night range of surface temperature (maximum minus minimum over the cell's own local day) is regressed on daily-mean column dust optical depth, with a quadratic in season:

    DTR = a + b·tau + c·x + d·x²

- **Mars:** OpenMARS reanalysis, Mars Year 34 (Ls ≈ 193°–307°, the 2018 global dust storm), 5° grid, 45°S–45°N, sols with surface CO₂ ice removed.
- **Earth:** MERRA-2, 15 May–14 July 2020, 10–30°N, 20°W–20°E, land cells (land fraction > 0.9), days with daily-mean cloud < 10 %.
- A ground check against AERONET and Integrated Surface Database stations, and a one-dimensional surface energy balance model.

Main result: at matched dust loading (optical depth ≤ 1.2) the range narrows by 16.3 % (Mars) and 16.6 % (Earth) of the clear-day range per unit optical depth.

## Contents

| Folder | What is in it |
|---|---|
| `scripts/` | `mars_earth_dust_analysis.py` (main analyses, Figures 2, 4, S1, S2), `robustness_tests.py` (Table S1), `mars_earth_extra_figures.py` (Figures 3, S3–S7), `study_area.py` (Figure 1). |
| `data/` | How to obtain the raw input data (not redistributed here) and `download_ground_and_ti.py`, which fetches the AERONET, station and thermal inertia files. |
| `derived_data/` | Daily per-cell tables and per-cell sensitivities computed from the raw data, enough to redo the regressions without downloading the reanalyses. Columns are described in `derived_data/README.md`. |
| `results/` | Result tables quoted in the paper. |
| `figures/main/`, `figures/supplementary/` | The figures as submitted (PNG, 400 dpi). |

## How to run

The scripts were written for Google Colab with the data on Google Drive.

1. Download the raw data as described in `data/README.md` and arrange it as shown there.
2. Edit the paths at the top of each script (`OPENMARS_GLOB`, `MERRA_DIR`, `TI_FILE`, `GROUND_DIR`, `RESULTS`).
3. Install the packages in `requirements.txt` (`pip install -r requirements.txt`).
4. Run, in this order: `scripts/mars_earth_dust_analysis.py` (1–2 min), `scripts/robustness_tests.py` (several minutes; it re-runs the main script first), `scripts/mars_earth_extra_figures.py` (about 15 s) and `scripts/study_area.py` (a few seconds).

Tested with Python 3.13, numpy 2.5.3, pandas 3.0.5, xarray 2026.12.0, matplotlib 3.11.2, scipy 1.18.1.

## Data sources and credit

All raw data are public; please cite the original sources (full list in `data/README.md`): OpenMARS (https://doi.org/10.21954/ou.rd.24573205; Holmes et al., 2020), MERRA-2 (collection DOIs in `data/README.md`; Gelaro et al., 2017; Randles et al., 2017), AERONET Version 3 (Giles et al., 2019), NOAA Integrated Surface Database (Smith et al., 2011), and the TES thermal inertia map (PDS data set MGS-M-TES-5-TIMAP-V1.0, https://doi.org/10.17189/1519489; Putzig & Mellon, 2007).

## Licence

Code: MIT (`LICENSE`). Derived data, result tables and figures: Creative Commons Attribution 4.0 (`LICENSE-CC-BY-4.0.txt`). Raw input data remain under their providers' terms.

## Contact

Shamin Rownok Sarder, Department of Oceanography and Hydrography, Bangladesh Maritime University, Dhaka, Bangladesh. ocn23010.shamin@bmu.edu.bd

## How to cite

See `CITATION.cff`, or cite the Zenodo DOI above.
