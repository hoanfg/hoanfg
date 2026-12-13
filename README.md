<p align="center">
  <img src="./assets/banner.svg" alt="hoanfg — Spatial Econometrics & Remote Sensing" width="100%" />
</p>

Independent researcher & builder exploring **spatial econometrics**, **remote sensing**, and **reproducible quantitative urban analysis**. My work focuses on turning satellite nighttime radiance into transparent, regression-ready spatial datasets with explicit statistical diagnostics.

---

### Research Focus

- **Nighttime Lights (NTL) Econometrics** — sub-national economic activity measurement from NOAA VIIRS DNB annual composites, radiance concentration (Gini, Lorenz, Pareto tail), and radial urban gradients.
- **Local Spatial Autocorrelation** — exact conditional-permutation Local Moran's *I* (LISA), Benjamini–Hochberg FDR multiple-testing control, and Space-Time LISA / spatial Markov transitions.
- **Reproducible Spatial Validation** — explicit MAUP diagnostics (cell-size dependence below 1 km), boundary-cell weighting, cross-validation against GHSL built-up/population layers, and numerical parity audits against `PySAL`/`esda`.

---

### Selected Software

#### [`spatial-app`](https://github.com/hoanfg/spatial-app) — End-to-End VIIRS Nighttime Lights & LISA Engine

> **Live App:** [spatial-app.streamlit.app](https://spatial-app.streamlit.app/) · **Coverage:** Europe, OECD, Vietnam, China (GADM v4.1)

<p align="center">
  <a href="https://spatial-app.streamlit.app/">
    <img src="./assets/spatial_app_preview.jpg" alt="NTL Spatial Econometrics live interface" width="100%" />
  </a>
</p>

An open spatial econometrics platform that takes any supported administrative boundary from GADM v4.1, builds an equal-area UTM analysis grid, extracts VIIRS DNB radiance and quality bands in memory via Google Earth Engine, and exports regression-ready cell-level and panel-level datasets.

| Dimension | Implementation |
|---|---|
| **Data & Boundaries** | NOAA VIIRS DNB (463.83 m native) via Google Earth Engine · Multi-country GADM v4.1 GeoParquet boundaries (Europe, OECD, Vietnam, China) |
| **Spatial Statistics** | Global & Local Moran's *I* (`O(n log n)` vectorized conditional permutations), BH-FDR adjustment, Space-Time LISA & directional Markov matrices |
| **Diagnostics & Audits** | Built-in A02 raster schema & cloud-free coverage checks, GHSL external validation (block-bootstrapped Spearman ρ & AUC), CI numerical parity against `esda` |
| **Performance** | Sub-3s interactive execution via in-memory raster zonal extraction, GeoParquet caching, and lazy rendering |

---

### Methodological Principles

1. **No black-box defaults** — every spatial weight matrix, permutation floor, clipping rule, and MAUP caveat is exposed directly in the UI and exported metadata.
2. **Numerical parity first** — custom vectorized spatial statistics are tested in CI against reference implementations (`PySAL` / `esda`) before shipping UI changes.
3. **Econometrics-ready outputs** — CSV and GeoJSON exports preserve 100% of observations with explicit border-cell flags, UTM centroids, area weights, and LISA regime classifications for Stata, R, or Python panel workflows.

---

### Core Stack

`Python` · `GeoPandas` · `Shapely` · `Rasterio` · `exactextract` · `NumPy / SciPy` · `Google Earth Engine` · `PySAL / esda` · `Folium` · `Altair` · `Streamlit` · `GeoParquet`

---

<p align="center">
  <sub>Open to feedback, replication checks, and discussions on spatial econometrics &amp; remote sensing · <a href="https://github.com/hoanfg/spatial-app/issues">Open an issue</a></sub>
</p>
