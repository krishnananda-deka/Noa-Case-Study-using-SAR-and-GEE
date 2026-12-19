# 🌊 Darrang District Flood Mapping & Exposure Analysis (Monsoon 2026)

Satellite-based flood extent mapping, cropland exposure assessment, breach-distance analysis, and cross-sensor validation for the **August 5, 2026 Darrang flood (Assam, India)** using **Sentinel-1D SAR**, **Sentinel-2 Optical (NDWI)**, **Google Earth Engine (GEE)**, and **Python (Google Colab)**.

---

## 📌 Event Overview
On **August 5, 2026**, heavy monsoon flows breached embankments in the Mangaldoi area of Darrang district—specifically affecting **Bengabara** (Noa River) and **Naharbari** (Kulsi River). On August 8, 2026, Assam Chief Minister Himanta Biswa Sarma visited both breach sites to inspect damage, review relief camps, and order embankment reinforcement.

---

## ✨ Key Findings

| Metric | Result |
| :--- | :--- |
| **Wave 1 Major Peak (Jul 20, 2026)** | **126.99 km²** (9.38 km² cropland) |
| **Pre-Breach Recession (Aug 01, 2026)** | **63.04 km²** (4.63 km² cropland) |
| **Post-Breach Flood (Aug 13, 2026)** | **70.67 km²** (3.98 km² cropland) |
| **Newly Flooded After Aug 5 (Aug 13 vs Aug 01)** | **52.74 km²** (2.11 km² cropland) |
| **Late-August Wave (Aug 25, 2026)** | **79.56 km²** (4.68 km² cropland) |
| **Validation Accuracy (S1 vs S2 NDWI, n = 120)** | **84.2% OA** \| **Kappa: 0.683** |
| **Flood Class User's Accuracy** | **100.0%** (0 false positives) |

### Breach Distance Profile (August 13, 2026)
Measured cumulatively from **Bengabara** (`26.5084°N, 91.9781°E`) and **Naharbari** (`26.5092°N, 91.9718°E`):

- `≤ 1 km`: **0.003 km²**
- `≤ 2 km`: **0.003 km²**
- `≤ 5 km`: **0.021 km²**
- `≤ 10 km`: **0.200 km²**
- `≤ 15 km`: **2.730 km²**

> Floodwater concentrated downstream along the flatter southern Brahmaputra floodplain rather than remaining pooled near the slightly higher upstream breach sites 8 days after the event.

---

## 🛰️ Datasets Used (Google Earth Engine)

| Dataset | GEE Asset ID | Purpose |
| :--- | :--- | :--- |
| **Sentinel-1D GRD (IW, VV)** | `COPERNICUS/S1_GRD` | Flood detection (`ASCENDING`, 11:56 UTC) |
| **Sentinel-2 SR Harmonized** | `COPERNICUS/S2_SR_HARMONIZED` | Same-day validation (`2026-08-13`, NDWI > 0.0) |
| **JRC Global Surface Water** | `JRC/GSW1_4/GlobalSurfaceWater` | Permanent river masking (`seasonality >= 10`) |
| **SRTM DEM (30 m)** | `USGS/SRTMGL1_003` | Terrain slope mask (`slope < 5°`) |
| **ESA WorldCover v200** | `ESA/WorldCover/v200/2021` | Cropland (40) & Built-up (50) exposure |
| **District Boundary** | `FAO/GAUL/2015/level2` | Darrang boundary (`ADM2_NAME = 'Darrang'`) |

---

## 🔬 Methodology
1. **Preprocessing:** Mosaicked two Sentinel-1D `ASCENDING` tiles per date (`Jul 08`, `Jul 20`, `Aug 01`, `Aug 13`, `Aug 25, 2026`) and built a dry pre-monsoon baseline (`Apr 1 – May 15, 2026`). Applied a `50 m` circular focal median speckle filter.
2. **Thresholding & Change Detection:** Inspected the `2026-08-13` trimodal VV histogram (deep water peak `−26.0 dB`, shallow/flooded paddy `−18.0 dB`, water–land valley **`−15.0 dB`**, land `−9.5 dB`). Multi-date time series used `VV < −17.0 dB` and `baseline − flood > 2.0 dB`; post-Aug 5 spatial mapping, breach rings, and validation used the tuned valley threshold **`VV < −15.0 dB`**.
3. **Masking:** Removed permanent water (`JRC seasonality >= 10`) and steep slopes (`SRTM slope >= 5°`).
4. **Exposure & Breach Distance:** Overlaid flood masks with `ESA/WorldCover/v200` and computed cumulative flooded area inside `1, 2, 5, 10, 15 km` buffers around Bengabara and Naharbari.
5. **Accuracy Assessment:** Compared S1 flood classification against cloud-masked same-day **Sentinel-2 NDWI** (`2026-08-13`) using `120` stratified random points (60 flood, 60 non-flood). Confusion matrix: `[[41, 0], [19, 60]]`.

---

## 📊 Visualizations
*(Update filenames below to match your repo folder)*

- **Final Flood Extent Map:** `darrang_2026_final_map_300dpi.png`
- **Multi-Date Flood Extent Chart:** `darrang_2026_total_flood.png`
- **Flooded Cropland Exposure Chart:** `darrang_2026_cropland_exposure.png`
- **Breach Distance Curve:** `darrang_2026_breach_distance.png`
- **Confusion Matrix Heatmap:** `darrang_2026_confusion_matrix.png`

---

## ⚙️ How to Reproduce
1. **Google Earth Engine (JavaScript):** Run the GEE scripts for scene discovery, flood extraction, JRC/SRTM masking, breach distance, and validation point export.
2. **Google Colab / Python:**
   ```bash
   pip install earthengine-api matplotlib seaborn pandas numpy requests pillow
   ```
   Authenticate with your GEE Cloud Project ID (`ee.Authenticate()` → `ee.Initialize(project='YOUR_PROJECT_ID')`) and run the Colab script to generate all 300 DPI maps, charts, and summary CSVs.

---

## ⚠️ Limitations
- **Built-up Detection:** Urban/settlement exposure appears near `0 km²` due to double-bounce radar scattering in VV polarization.
- **Omission Errors:** All 19 discrepancies against S2 NDWI are omission errors from shallow or vegetated floodwaters.
- **Legacy Boundaries & LULC:** `FAO/GAUL/2015/level2` reflects the undivided Darrang boundary (including Udalguri), and `ESA/WorldCover/v200` represents 2021 land cover.
- **Revisit Lag:** The 8-day gap between the August 5 breaches and the August 13 Sentinel-1D pass means localized immediate flooding near the breaches had partially drained.

---

## 📚 References & Sources
- European Space Agency (ESA) — Copernicus Sentinel-1D & Sentinel-2 archives via Google Earth Engine
- Pekel et al. (2016) — JRC Global Surface Water Mapping Layers (`v1.4`)
- Zanaga et al. (2022) — ESA WorldCover `v200` (2021)
- Landis & Koch (1977) — Kappa agreement scale (`0.61–0.80`: Substantial Agreement)
- *The Assam Tribune*, *The Economic Times*, *Morung Express* (August 5–9, 2026 reports on the Noa and Kulsi embankment breaches)
