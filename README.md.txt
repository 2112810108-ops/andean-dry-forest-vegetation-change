Patch-level vegetation dynamics in Andean dry forests

This repository contains the full reproducible workflow for the manuscript:

“Apparent stability masks hidden declines in Andean dry forests: a patch-level time-series and machine learning approach”

Overview

This study analyzes vegetation dynamics in fragmented Andean dry forests (Huanta, Peru) using:

Sentinel-2 time series (2018–2024)
Vegetation indices: NDVI, SAVI, MSAVI, EVI
Patch-level analysis
Non-parametric trends (Mann–Kendall, Sen’s slope)
Linear mixed-effects models
Clustering of functional patch types
Machine learning (Random Forest, XGBoost)
Explainable AI (SHAP)
Repository structure
.
├── data/
│   ├── NDVI.xlsx
│   ├── SAVI.xlsx
│   ├── MSAVI.xlsx
│   ├── EVI.xlsx
│   ├── AREA.xlsx
│   ├── ELEVATION.xlsx
│   └── CHIRPS.xlsx
│
├── outputs/
│   ├── Huanta_patch_trend_results_all_indices.csv
│   ├── Huanta_patch_trend_counts_by_index.csv
│   └── Huanta_patch_trend_summary_stats.csv
│
├── notebooks/
│   └── analysis_pipeline.ipynb
│
├── requirements.txt
└── README.md
Installation

It is recommended to use a clean Python environment.

Option 1: pip
pip install pandas numpy matplotlib seaborn scipy statsmodels scikit-learn xgboost shap pymannkendall
Option 2: requirements.txt
pip install -r requirements.txt
Required libraries
pandas
numpy
matplotlib
seaborn
scipy
statsmodels
scikit-learn
xgboost
shap
pymannkendall
How to run
Place all input Excel files in the data/ folder
Open the notebook:
notebooks/analysis_pipeline.ipynb
Run all cells sequentially
Workflow

The pipeline performs:

Data loading and cleaning
Time-series construction (semiannual composites)
Trend analysis:
Mann–Kendall test
Sen’s slope
Variability metrics (CV)
Environmental integration:
elevation
precipitation
patch area
Mixed-effects modeling
Functional clustering of patches
Machine learning modeling:
Random Forest
XGBoost
SHAP analysis for interpretability
Export of final datasets
Outputs

The main outputs include:

Patch-level trend results
Trend classification summaries
Statistical summaries of vegetation dynamics

All outputs are saved in the outputs/ folder.

Data availability

All data used in this study are provided as processed Excel files derived from:

Sentinel-2 surface reflectance data (Google Earth Engine)
CHIRPS precipitation dataset
SRTM elevation data

These datasets were preprocessed and aggregated to patch-level time series.

Reproducibility

This repository contains the full pipeline required to reproduce all analyses presented in the manuscript, including:

data preprocessing
statistical modeling
machine learning workflows
figure generation
License

This project is released under an open license to support reproducible research.

Contact

For questions regarding the code or data:

Corresponding author:
Luis De Los Santos Valladares

Notes
The workflow is optimized for clarity and reproducibility rather than computational efficiency
All analyses are performed at patch level
Machine learning models are used for interpretation, not only prediction
