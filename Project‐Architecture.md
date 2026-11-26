# Project Architecture

This page describes the structure of the codebase and the role of each key file.

## 📂 File Structure
```
.
├── README.md
├── requierements.txt
└── src/
   ├── constant.py
   ├── features.py
   ├── clustering.py
   ├── utils.py
   ├── pipeline.py
   ├── dashboard.py
   ├── donnees/
   └── images/
```


## 🗺️ Module Responsibilities

| File | Purpose |
| :--- | :--- |
| `constant.py` | Stores global constants, such as the output directory path (`PATH_OUTPUT`). |
| `features.py` | Contains all functions for extracting the 6 different image descriptors (HIST, HOG, HSV, SIFT, CNN, ResNet). |
| `clustering.py` | Contains the implementations of the `KMEANS`, `KMEDOIDS`, and `Agglomerative_Clustering` classes, plus the `show_metric` function. |
| `utils.py` | Provides helper functions for dimensionality reduction (`conversion_3d` with t-SNE) and data export (`create_df_to_export`). |
| `pipeline.py` | The main script that orchestrates the entire process: loads images, extracts features, runs all clustering algorithms, calculates metrics, and exports the results. |
| `dashboard.py` | The Streamlit application that provides an interactive web interface to visualize the clustering results and metrics. |