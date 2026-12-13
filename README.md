<p align="center">
  <img src="./assets/banner.svg" alt="hoanfg - Spatial econometrics and remote sensing" width="100%" />
</p>

Learning **spatial econometrics**, **remote sensing**, and **reproducible quantitative urban analysis** by building open-source tools. Currently focused on turning satellite nighttime radiance into transparent, regression-ready spatial datasets with explicit statistical diagnostics.

---

### Research focus

- **Nighttime lights (NTL) econometrics**: sub-national economic activity measurement from NOAA VIIRS DNB annual composites, radiance concentration (Gini, Lorenz, Pareto tail), and radial urban gradients.
- **Local spatial autocorrelation**: exact conditional-permutation Local Moran's *I* (LISA), Benjamini-Hochberg FDR multiple-testing control, and space-time LISA / spatial Markov transitions.
- **Reproducible spatial validation**: explicit MAUP diagnostics (cell-size dependence below 1 km), boundary-cell weighting, cross-validation against GHSL built-up/population layers, and numerical parity audits against `PySAL`/`esda`.

---

### Selected software

#### [`spatial-app`](https://github.com/hoanfg/spatial-app): end-to-end VIIRS nighttime lights and LISA engine

> **Live app:** [spatial-app.streamlit.app](https://spatial-app.streamlit.app/) · **Coverage:** Europe, OECD, Vietnam, China (GADM v4.1)

<p align="center">
  <a href="https://spatial-app.streamlit.app/">
    <img src="./assets/spatial_app_v3.jpg" alt="NTL spatial econometrics live interface" width="100%" />
  </a>
</p>

An open spatial econometrics platform that takes any supported administrative boundary from GADM v4.1, builds an equal-area UTM analysis grid, extracts VIIRS DNB radiance and quality bands in memory via Google Earth Engine, and exports regression-ready cell-level and panel-level datasets.

| Dimension | Implementation |
|---|---|
| **Data & boundaries** | NOAA VIIRS DNB (463.83 m native) via Google Earth Engine · Multi-country GADM v4.1 GeoParquet boundaries (Europe, OECD, Vietnam, China) |
| **Spatial statistics** | Global and Local Moran's *I* (`O(n log n)` vectorized conditional permutations), BH-FDR adjustment, space-time LISA and directional Markov matrices |
| **Diagnostics & audits** | Built-in A02 raster schema and cloud-free coverage checks, GHSL external validation (block-bootstrapped Spearman ρ and AUC), CI numerical parity against `esda` |
| **Performance** | Sub-3s interactive execution via in-memory raster zonal extraction, GeoParquet caching, and lazy rendering |

---

### Methodological principles

1. Every spatial weight matrix, permutation floor, clipping rule, and MAUP caveat is exposed directly in the UI and exported metadata.
2. Custom vectorized spatial statistics are tested in CI against reference implementations (`PySAL` / `esda`) before shipping UI changes.
3. CSV and GeoJSON exports preserve 100% of observations with explicit border-cell flags, UTM centroids, area weights, and LISA regime classifications for Stata, R, or Python panel workflows.

---

### Core stack

`Python` · `GeoPandas` · `Shapely` · `Rasterio` · `exactextract` · `NumPy / SciPy` · `Google Earth Engine` · `PySAL / esda` · `Folium` · `Altair` · `Streamlit` · `GeoParquet`

---

<p align="center">
  <sub>Open to feedback, replication checks, and discussions on spatial econometrics and remote sensing · <a href="https://github.com/hoanfg/spatial-app/issues">Open an issue</a></sub>
</p>
