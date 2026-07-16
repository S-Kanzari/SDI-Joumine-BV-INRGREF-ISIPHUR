# Soil Degradation Index (SDI) Mapping Using Python

![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)
![GIS](https://img.shields.io/badge/GIS-Spatial%20Analysis-orange.svg)
![Status](https://img.shields.io/badge/Status-Active-success.svg)

## Overview

This repository contains Python scripts for analyzing the spatial variability of soil properties and mapping the **Soil Degradation Index (SDI)** in the **Joumine Watershed (Northern Tunisia)**.

The workflow was developed within the framework of the **ISIPHUR Project (Innovation for Sustainability and Intelligent Identification of Territories Threatened by Desertification in the Mediterranean Area)**.

The scripts automatically perform statistical analyses, generate publication-quality boxplots, interpolate soil properties, calculate the Soil Degradation Index (SDI), and produce high-resolution thematic maps.

---

## Features

- Read soil property data from Excel files
- Compute descriptive statistics
- Export statistics to Excel
- Generate publication-quality horizontal boxplots
- Perform normality tests
- Perform ANOVA and Kruskal–Wallis tests
- Generate significance letters (Tukey or Dunn)
- Compute Soil Degradation Index (SDI)
- Produce interpolated maps using spatial interpolation
- Export publication-quality figures (PNG, TIFF)
- Automatic legends, north arrow, scale bar and coordinate grid

---

## Input Data

The scripts require:

- Excel file containing soil properties
- Watershed boundary (.BLN or Shapefile)
- Sampling coordinates (Longitude, Latitude)

### Soil Variables

#### Topsoil (0–30 cm)

- T_SAND
- T_SILT
- T_CLAY
- T_REF_BULK_DENSITY
- T_OC
- T_ECE

#### Subsoil (30–100 cm)

- S_SAND
- S_SILT
- S_CLAY
- S_REF_BULK_DENSITY
- S_OC
- S_ECE

#### Hydrological Variable

- AWC (Available Water Capacity)

---

## Outputs

The workflow automatically generates

### Statistics

- Descriptive statistics
- Mean
- Standard deviation
- Minimum
- Maximum
- Quartiles
- Excel report

### Figures

- Horizontal Boxplots
- Publication-quality plots
- Significance letters
- 300 dpi PNG figures

### Maps

- Sand
- Silt
- Clay
- Organic Carbon
- Bulk Density
- Electrical Conductivity
- Available Water Capacity
- Soil Degradation Index (SDI)

### Export Formats

- XLSX
- PNG
- TIFF
- CSV

---

## Soil Degradation Index (SDI)

The SDI is calculated from five normalized indicators:

- Organic Carbon (OC)
- Bulk Density (BD)
- Electrical Conductivity (ECE)
- Sand Content (SAND)
- Available Water Capacity (AWC)

The indicators are normalized using the Min–Max method before computing the final index.

---

## Project Structure

```
SDI_Project/
│
├── Data/
│   ├── HWSD_Joumine.xlsx
│   ├── Points.xlsx
│   └── Joumine.bln
│
├── Scripts/
│   ├── SDI.py
│   ├── Statistics.py
│   ├── BoxPlot.py
│   ├── HeatMaps.py
│   ├── LocationMap.py
│   └── Utils.py
│
├── Outputs/
│   ├── Statistics/
│   ├── Figures/
│   ├── Maps/
│   └── SDI/
│
├── requirements.txt
└── README.md
```

---

## Required Python Packages

```bash
pip install numpy pandas matplotlib scipy geopandas rasterio shapely pykrige scikit-learn openpyxl contextily
```

or

```bash
pip install -r requirements.txt
```

---

## Workflow

```
HWSD v1.2
      │
      ▼
Read Excel Data
      │
      ▼
Descriptive Statistics
      │
      ▼
Publication Boxplots
      │
      ▼
Normality Tests
      │
      ▼
Statistical Comparison
      │
      ▼
Spatial Interpolation
      │
      ▼
Heat Maps
      │
      ▼
SDI Calculation
      │
      ▼
SDI Maps
```

---

## Study Area

**Joumine Watershed**

- Northern Tunisia
- Bizerte Governorate
- Mediterranean climate
- Strategic watershed supplying Joumine Dam

---

## Applications

The scripts can be used for

- Soil degradation assessment
- Soil quality evaluation
- Watershed management
- Precision agriculture
- Desertification studies
- GIS analysis
- Spatial interpolation
- Environmental monitoring
- Scientific publications

---

## Future Development

The next version will include

- Sentinel-2 integration
- Sentinel-1 SAR data
- Landsat time series
- Google Earth Engine
- Machine Learning models
- Random Forest
- XGBoost
- Support Vector Machine
- Deep Learning
- Soil degradation prediction
- Climate change scenarios
- Interactive WebGIS Dashboard

---
## License

This project is released under the **MIT License**.

---

## Acknowledgements

This work was developed within the **ISIPHUR Project**, which aims to improve the monitoring and assessment of land degradation using geospatial technologies, remote sensing, GIS, and artificial intelligence.

--------
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21401337.svg)](https://doi.org/10.5281/zenodo.21401337)
