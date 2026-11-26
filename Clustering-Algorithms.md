# Clustering Algorithms

This project compares three different algorithms to group the snack images.

## 1. KMeans
*   **Implementation**: `KMEANS` class (from scratch).
*   **How it works**: It partitions data into K clusters by iteratively assigning each point to the nearest cluster center (centroid) and then recalculating the centers as the mean of the points in the cluster.
*   **Rationale**: The number of clusters (K=20) is known in advance. The model was already implemented in a previous lab session (TP 3), saving development time.

## 2. KMedoids
*   **Implementation**: `KMEDOIDS` class (from scratch).
*   **How it works**: Similar to KMeans, but the center of a cluster is always a **real data point** (a medoid) from the dataset, not a virtual mean.
*   **Rationale**: It is more **robust to outliers**. Initialization with real points is also more stable than KMeans' random initialization. It can also work with non-Euclidean distances.

## 3. Agglomerative Clustering
*   **Implementation**: `Agglomerative_Clustering` class (wrapper for `sklearn`).
*   **How it works**: A hierarchical method that starts with each point as its own cluster and iteratively merges the closest pairs of clusters until a single cluster is formed or the desired number (K=20) is reached.