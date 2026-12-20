<p align="center">
  <img src="Logo%20VI%20Calculator.png" alt="VI Calculator logo" width="320">
</p>

<h1 align="center">VI Calculator</h1>

<p align="center">
  An interactive Google Earth Engine web app to compute, map and chart <b>18 vegetation indices</b> from Sentinel-2 imagery over the olive groves of Apulia (Puglia), Italy.
</p>

<p align="center">
  <a href="https://tree-progression-drying-data.projects.earthengine.app/view/vi-calculator"><b>Open the live app</b></a>
</p>

---

<!--
  IMAGE PLACEHOLDER 1 (main screenshot)
  1. Create a folder called docs/images in this repository (GitHub: Add file -> Upload files, type the folder name in the path).
  2. Upload a screenshot of the app, for example app-overview.png.
  3. Keep the file name below identical to the one you uploaded.
-->
![VI Calculator interface](docs/images/app-overview.png)
*Screenshot placeholder: the full app, with the control panel on the left and the map on the right.*

---

## Table of contents

1. [Overview](#overview)
2. [Main features](#main-features)
3. [Data sources](#data-sources)
4. [Vegetation indices](#vegetation-indices)
5. [How to use the app](#how-to-use-the-app)
6. [Outputs](#outputs)
7. [Olive varieties and regions](#olive-varieties-and-regions)
8. [How it works (processing details)](#how-it-works-processing-details)
9. [Repository content](#repository-content)
10. [Running the code yourself](#running-the-code-yourself)
11. [Known limitations](#known-limitations)
12. [License](#license)
13. [Author and contact](#author-and-contact)

---

## Overview

**VI Calculator** lets you monitor the vegetation state of olive groves in Apulia without writing any code. You choose a time period, a vegetation index and an area, and the app returns:

- a colour-coded map of the index,
- a legend with the minimum and maximum values,
- a histogram of the pixel values,
- time-series charts,
- an exportable image,
- and, for NDVI, an animation.

The app was built with the Google Earth Engine (GEE) JavaScript API and it works directly in the browser. No installation is needed.

It was developed to support the study of olive tree vegetation, including the analysis of how the vegetation changes from one year to another (a "Δ variation" mode).

## Main features

- **18 vegetation indices** computed on the fly from Sentinel-2 Level-2A data.
- **Two ways to choose the period**: a whole year (`YYYY`) or a custom date range (`YYYY-MM-DD`).
- **Δ Variation mode**: compare the selected period with another year and map the difference.
- **Three ways to choose the area**:
  - predefined olive-grove regions (North, Central, South Apulia),
  - one drawn land (point or polygon),
  - several drawn lands compared on the same map.
- **Olive variety layers** (Peranzana, Rotondella, Coratina, Cima di Bitonto, Cima di Mola, Ogliarola Salentina, Cellina di Nardo, Ogliarola Garganica).
- **Colour legend** adapted to each index.
- **Min / Max panel** (⇅ checkbox) for the displayed image.
- **Histogram** of the index values.
- **Time-series charts** in a side panel.
- **Download button** to export the map as an RGB image to Google Drive (10 m resolution).
- **NDVI animation** (GIF) over the selected period.
- **Built-in help** window with the name and formula of every index.

## Data sources

| Data | Earth Engine ID | Use |
|------|-----------------|-----|
| Sentinel-2 Surface Reflectance (harmonized) | `COPERNICUS/S2_SR_HARMONIZED` | Computation of all vegetation indices |
| MODIS Terra Vegetation Indices 16-day (MOD13A2, v061) | `MODIS/061/MOD13A2` | NDVI animation (GIF) |
| Olive-grove polygons (Puglia, North, Central, South) | Earth Engine assets of the project | Clipping the maps to olive groves only |
| Olive variety polygons | Defined in the script | Map layers by variety |

Sentinel-2 bands used:

| Band | Name | Wavelength |
|------|------|------------|
| B2 | Blue | 490 nm |
| B3 | Green | 560 nm |
| B4 | Red | 665 nm |
| B5 | Red Edge 1 | 705 nm |
| B8 | Near Infrared (NIR) | 842 nm |
| B11 | Short-Wave Infrared (SWIR) | 1610 nm |

## Vegetation indices

The app computes the following indices (formulas as implemented in the script):

| # | Index | Name | Formula |
|---|-------|------|---------|
| 1 | RVI | Ratio Vegetation Index | `NIR / RED` |
| 2 | NDVI | Normalized Difference Vegetation Index | `(NIR − RED) / (NIR + RED)` |
| 3 | NDRE | Normalized Difference Red Edge | `(NIR − RE1) / (NIR + RE1)` |
| 4 | GNDVI | Green NDVI | `(NIR − GREEN) / (NIR + GREEN)` |
| 5 | NDGRI | Normalized Difference Green-Red Index | `(GREEN − RED) / (GREEN + RED)` |
| 6 | TVI | Transformed Vegetation Index | `√(NDVI + 0.5)` |
| 7 | MTVI | Modified Triangular Vegetation Index | `1 / (2 · (1.2·(NIR − GREEN) − 2.5·(RED − GREEN)))` |
| 8 | SAVI | Soil Adjusted Vegetation Index | `((NIR − RED) / (NIR + RED + L)) · (1 + L)`, L = 0.5 |
| 9 | OSAVI | Optimized SAVI | `(NIR − RED) / (NIR + RED + 0.16)` |
| 10 | SAVI2 | Soil Adjusted Vegetation Index 2 | `NIR / RED` |
| 11 | MSAVI | Modified SAVI | `0.5 · (2·NIR + 1 − √((2·NIR + 1)² − 8·(NIR − RED)))` |
| 12 | EVI | Enhanced Vegetation Index | `2.5 · (NIR − RED) / (NIR + 6·RED − 7.5·BLUE + 1)` |
| 13 | EVI2 | Enhanced Vegetation Index 2 | `2.5 · (NIR − RED) / (NIR + 2.4·RED + 1)` |
| 14 | GDVI | Generalized Difference Vegetation Index | `(RVI^n − 1) / (RVI^n + 1)`, n = 1 |
| 15 | LSWI | Land Surface Water Index | `(NIR − SWIR) / (NIR + SWIR)` |
| 16 | NDWI | Normalized Difference Water Index | `(GREEN − SWIR) / (GREEN + SWIR)` |
| 17 | GCI | Green Chlorophyll Index | `(NIR / GREEN) − 1` |
| 18 | RECI | Red Edge Chlorophyll Index | `(NIR / RED) − 1` |

> Each index has its own colour palette and value range for the map and legend, defined in the `visParams` object of the script.

## How to use the app

<!--
  IMAGE PLACEHOLDER 2 (control panel)
  Upload a close-up of the left control panel as docs/images/control-panel.png
-->
![Control panel](docs/images/control-panel.png)
*Screenshot placeholder: the left control panel.*

### 1. Select the period

Under **Select Period**, choose the **Date Type**:

- **`YYYY-MM-DD`** (default): type a **Start Date** and an **End Date**.
- **`YYYY`**: pick a whole year from the list (2017 to 2023).

Rules applied by the app:

- dates must use the format `YYYY-MM-DD`;
- dates cannot be before 2017 or in the future;
- the start and end date cannot be the same;
- the end year cannot be earlier than the start year.

### 2. (Optional) Calculate a variation

Tick the **Δ** checkbox next to the Date Type selector and choose a **Var ΔYear**. The app computes the selected index for both periods and maps the difference (later period minus the selected period). The option is not available when the selected year is 2023, because there is no later year to compare with.

### 3. Select the vegetation index

Choose one of the 18 indices from the **VI Index** menu. Click **Help** to open a panel with the name and formula of each index.

### 4. Select the region of interest

Under **Select Region of Interest** you have two options:

- **SELECT ROI**: use the predefined olive-grove regions. Tick **OG North**, **OG Central** or **OG South** (only one at a time).
- **DRAW ROI**: draw your own area on the map with the point or polygon tool.

When you draw, choose a **Land Type**:

| Land type | What it does |
|-----------|--------------|
| **1. Default** | Uses the predefined regions (North, Central, South). |
| **2. One Land** | Analyzes one point or polygon that you draw. |
| **3. Different Lands** | Draws several polygons and shows them on the same map and chart, so they can be compared. The app expects at least three polygons for this mode. |

The point or the centre of each polygon must fall inside one of the three Apulian regions, otherwise the app reports that it is outside all regions. Use **Clear ROI Selections** to start drawing again and **↺ RETURN** to go back to the initial choices.

### 5. Run

- **⎗ ADD MASK** adds the index map to the map view.
- **⎘ ADD GRAPHS** opens the right-hand panel with the time-series charts.
- **ADD ANIMATION** (available for NDVI) creates an animated GIF and shows a link to open it.
- **CLEAR ALL** removes all layers and charts.
- **minimize Panel / Open Panel** hides and shows the control panel, to give more room to the map.

<!--
  IMAGE PLACEHOLDER 3 (result example)
  Upload a screenshot of an NDVI map with legend as docs/images/ndvi-map.png
-->
![Example of an NDVI map](docs/images/ndvi-map.png)
*Screenshot placeholder: example of an NDVI map with its legend.*

## Outputs

**Index map and legend.** The index is averaged over the selected period and clipped to the olive groves. A legend at the bottom right shows the colour scale.

**Min / Max values.** Tick the **⇅** checkbox to display the minimum and maximum value of the index inside the selected area.

**Histogram.** A histogram of the pixel values is added to the right panel for each map, so you can see how the values are distributed.

**Time-series charts.**
- For one land, a chart shows how NDVI, NDRE, GCI, EVI2, NDGRI and LSWI change over the selected period.
- For different lands, one line per land shows the evolution of the selected index.

<!--
  IMAGE PLACEHOLDER 4 (charts)
  Upload a screenshot of the right-hand charts panel as docs/images/charts.png
-->
![Charts panel](docs/images/charts.png)
*Screenshot placeholder: time-series chart and histogram.*

**Download.** The **⇓ INDEX** button starts an export task of the map as an RGB image (10 m resolution) to your Google Drive. You need to be signed in to Earth Engine and run the task from the **Tasks** tab.

**Animation.** For NDVI, the app builds an animated GIF from the MODIS NDVI series over the chosen period and gives a link to open it.

## Olive varieties and regions

The app contains map layers for eight olive varieties. They are grouped by region:

| Region | Varieties shown |
|--------|-----------------|
| **North** | Peranzana, Rotondella, Coratina, Ogliarola Garganica |
| **Central** | Coratina, Cima di Bitonto, Cima di Mola |
| **South** | Ogliarola Salentina, Cellina di Nardo |

When you use **Different Lands**, the layers of the variety that you are inspecting are used to label the chart title.

## How it works (processing details)

1. **Filter Sentinel-2 images** that intersect the selected area and the selected dates, keeping only scenes with `CLOUD_COVERAGE_ASSESSMENT` below 1 % (below 0.1 % for the multi-index time-series chart).
2. **Select the bands** B2, B3, B4, B5, B8 and B11 and compute all the vegetation indices for each image.
3. **Select the requested index** and compute the **mean** over the period (a temporal composite).
4. **Clip** the result to the selected land and to the olive-grove polygons of the region.
5. For the **Δ variation**, repeat steps 1 to 4 for the comparison year and subtract the two images. When several lands are shown, the difference is divided by 2.
6. **Min / Max** values are computed with `reduceRegion` at 30 m. Histograms and chart statistics are computed at 10 m.
7. The map layers, legend and charts are built with the Earth Engine `ui` library.

## Repository content

| File | Description |
|------|-------------|
| `VIs_Calculator_V1_25_05_2024` | Version 1 of the script |
| `VIs_Calculator_V2_02_06_2024` | Version 2 |
| `VIs_Calculator_V3_22_06_2024` | Version 3 |
| `VIs_Calculator_V4_10_07_2024` | Version 4 |
| `VIs_Calculator_V5_11_07_2024` | Version 5 |
| `VIs_Calculator_V6_12_07_2024` | Version 6 |
| `VIs_Calculator_VF_12_07_2024` | **Final version (use this one)** |
| `Logo VI Calculator.png` | Logo of the app |
| `LICENSE` | GPL-3.0 license |

The files are Earth Engine scripts (JavaScript), saved without a file extension. You can paste their content in the Code Editor.

## Running the code yourself

1. Sign in to Earth Engine and open the [Code Editor](https://code.earthengine.google.com/).
2. Create a new script and paste the content of `VIs_Calculator_VF_12_07_2024`.
3. Make sure that the **assets** used by the script are accessible from your account. The script reads these assets:
   - `LogoApp`
   - `uliveti_Puglia`
   - `uliveti_North_Puglia`
   - `uliveti_Central_Puglia`
   - `uliveti_South_Puglia`

   They are stored in the Cloud project `tree-progression-drying-data`, so the paths look like `projects/tree-progression-drying-data/assets/<name>`. If you use your own copies, upload them to your own project and change the paths in the import section at the top of the script.
4. Click **Run**. The interface replaces the default map.
5. To publish it as a web app, click **Apps → New App**, select your script and choose your Cloud project.

## Known limitations

- The data starts in **2017** (first full year of Sentinel-2 L2A coverage used here) and the year selector stops at **2023**.
- The strict cloud filter (below 1 %) can leave **no images** for short periods or cloudy areas. If the map is empty, try a longer period.
- The analysis is limited to **Apulia**: points and polygons drawn outside the three regions are rejected.
- Large areas or long periods can take a while to compute, or hit Earth Engine memory limits.
- The animation uses **MODIS** data (about 1 km resolution), so it shows general trends and not field detail.
- The app depends on Earth Engine assets and on a Cloud project. If the project is deleted or the assets are not shared, the app will not load.

## License

This project is released under the **GNU General Public License v3.0**. See the [LICENSE](LICENSE) file for details.

## Author and contact

Developed by **Gledjan Meta**.

- GitHub: [@GledjanMeta](https://github.com/GledjanMeta)
- Contact: *add your email or LinkedIn here*

If you use this app or the code in your work, please credit the author and link to this repository.
