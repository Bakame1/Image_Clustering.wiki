# Dashboard Guide

The project includes an interactive dashboard built with Streamlit. It allows you to visually explore the clustering results and metrics.

## How to Launch

After running the pipeline (`python pipeline.py`), launch the dashboard from the `src` directory:
```bash
streamlit run dashboard.py
```

## Interface Overview
The dashboard is organized into three tabs and a sidebar.

## Sidebar Controls

* Algorithm: Select the clustering algorithm (kmeans, kmedoids, or agglomerative).
* Descriptor: Select the feature descriptor (HIST, HOG, HSV, SIFT, CNN, or RESNET).
* Cluster: Select a specific cluster ID (0-19) to highlight.

### Tab 1: Analysis by Descriptor
* Shows a 3D scatter plot of the clusters, reduced to 3 dimensions using t-SNE.
* The selected cluster from the sidebar is highlighted in red, allowing you to see its structure and separation from other clusters.

### Tab 2: Global Analysis
* Bar Chart: Compares the AMI score across all six descriptors for the selected algorithm. This gives a quick visual summary of which feature is most effective.
* Metrics Table: Displays the detailed scores (AMI, ARI, V-Measure, Silhouette) for each descriptor. The best score in each column is highlighted in green.

### Tab 3: Images by Cluster
* Displays a gallery of images (in a 4-column grid) that belong to the cluster selected in the sidebar.
* This is useful for visually inspecting what kind of images the algorithm has grouped together. Note that image paths are relative to the src directory.