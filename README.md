# Precipitation and Vegetation in Sicily (2005–2025)

Quantitative analysis of the relationship between precipitation (CHIRPS) and the NDVI vegetation index (MODIS MOD13Q1 V6.1) over Sicily, including spatial and temporal alignment of the two datasets, statistical testing, trend analysis, and anomaly detection.

## Research Questions

1. Is there a statistically significant correlation between precipitation and NDVI in Sicily?
2. With what time lag does vegetation respond to rainfall?
3. Do long-term trends (2005–2025) emerge, distinct from seasonal cyclicity?

## Repository Contents

| File | Description |
| --- | --- |
| `NDVI_vs_precipitazioni_Sicilia.ipynb` | Google Colab notebook containing the full pipeline: preprocessing, alignment, analysis, and plots |
| `Report_NDVI_Precipitazione_Sicilia.pptx` | 15-slide presentation covering methodology and results |

## Data

| Dataset | Variable | Resolution | Native CRS |
| --- | --- | --- | --- |
| **MODIS MOD13Q1 V6.1** | NDVI, 16-day composite (scale factor `0.0001`) | ~250 m | MODIS Sinusoidal |
| **CHIRPS** | Daily precipitation (mm) | 0.05° (~5 km) | EPSG:4326 |

The data are not included in the repository. The notebook expects two ZIP archives of GeoTIFF files (one for CHIRPS, one for MODIS), with filenames such as `20150101.tif` (CHIRPS) and `2005_01_17.tif` (MODIS), uploaded to Colab/Google Drive with the paths updated in the first cells.

Regional boundaries are downloaded from `openpolis/geojson-italy` (`limits_IT_regions.geojson`), so an internet connection is required.

## Pipeline

1. **MODIS preprocessing:** application of the scale factor, masking of values outside the valid MOD13 range (−2000…10000) and fill values.
2. **CHIRPS preprocessing:** negative values (NoData) converted to `NaN`.
3. **Spatial alignment:** reprojection of MODIS from the Sinusoidal projection to the CHIRPS grid (EPSG:4326, 39 × 77 cells) using `reproject_match`, followed by clipping to the boundaries of Sicily.
4. **Temporal alignment:** daily CHIRPS rainfall is summed over the same 16-day windows as the MODIS composites, yielding 483 observations.
5. **Missing data diagnostics:** comparison between bilinear, nearest, and average resampling, plus independent verification via block aggregation, to evaluate the effect of reprojection on the percentage of missing pixels.
6. **Time series:** spatial mean time series, moving averages, and descriptive statistics.
7. **Statistical analysis:** see below.

## Statistical Methods

* **Pearson and Spearman:** linear and monotonic correlation.
* **Mann-Whitney U:** NDVI difference between dry and wet periods (precipitation quartiles).
* **Cross-correlation with lag (0–6 composites):** optimal response lag.
* **STL decomposition, OLS, and Kendall tau:** long-term trend analysis.
* **Tercile classification and contingency matrix:** NDVI vs. precipitation.
* **Z-score (threshold $\vert{}z\vert{} \ge 2$):** anomaly detection and joint patterns (e.g., "Wet + High").

## Main Results

* **Moderate correlation:** Pearson $r = 0.399$, Spearman $\rho = 0.495$ (lag 0, $p < 10^{-6}$). The relationship is non-linear, so Spearman better describes the association.
* **Response lag:** optimal lag of 2 composites (~32 days), $r = 0.507$.
* **Dominant seasonality:** NDVI peaks in March–April and reaches its minimum in July–August.
* **Trend:** OLS and Kendall tau on raw data detect no significant trends ($p = 0.418$ and $0.218$). Adjusting for seasonality, the report indicates an increase of approximately +0.02 NDVI over 21 years.
* **Threshold effects:** above 10–20 mm, NDVI stabilizes (saturation); in the absence of rain, NDVI remains highly variable (vegetative inertia).
* **Anomalies:** the only significant anomalies are extreme rainfall peaks, concentrated in autumn and winter. Case study: the November 2021 event, followed by an NDVI increase about one month later.

## Generated Outputs

The notebook saves:

* `serie_temporali_MODIS_CHIRPS.csv`
* `tabella_modis_presentazione.png`
* `tabella_chirps_presentazione.png`
* `matrice_contingenza_heatmap.png`
* `timeline_anomalie.png`
* `top_10_precipitazioni_presentazione.png`
* `pattern_wet_high_presentazione.png`

## Requirements

Python 3 (tested on Google Colab) with:

```text
numpy pandas matplotlib seaborn scipy statsmodels
xarray rioxarray rasterio dask geopandas
cartopy earthengine-api geemap

```

Extra installation used in the notebook:

```bash
pip install rioxarray xarray cartopy

```

## How to Run

1. Open the notebook in Google Colab.
2. Upload the two ZIP archives (CHIRPS and MODIS) and update the `zip_file_path_chirps` / `zip_file_path_modis` paths.
3. Run the cells in order: the sections following preprocessing depend on the `modis_aligned` and `chirps_resampled` variables.

## Limitations and Notes

* About 70% of NDVI pixels are missing (sea and clouds, native MOD13Q1 masking). After reprojection, this percentage decreases, but the notebook shows that this is partly due to interpolation/aggregation rather than actual data recovery—something to keep in mind during interpretation.
* The analysis uses the regional spatial average and does not distinguish between crop types, soil, or irrigation.
* The Seasonal Mann-Kendall test and Sen's slope estimate cited in the report are not present in the notebook code, which implements STL + OLS and Kendall tau. Adding the corresponding cell is recommended to make that result reproducible.
* Some comments in the notebook reference K-Means/K-Medoids chapters that are not included in the file.
* `ee` and `geemap` are imported but unused, as the data are already provided as GeoTIFFs.

## Sources

* MODIS MOD13Q1 V6.1, NASA LP DAAC
* CHIRPS, Climate Hazards Center, UC Santa Barbara
* Regional boundaries: `openpolis/geojson-italy`