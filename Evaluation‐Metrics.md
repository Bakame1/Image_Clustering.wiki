# Evaluation Metrics

To evaluate the quality of our unsupervised clustering, we use seven different metrics. They help us understand how well the clusters align with the true 20 categories.

| Metric | Type | Interpretation | Rationale for Use |
| :--- | :--- | :--- | :--- |
| **ARI** (Adjusted Rand Index) | External | Measures the similarity between the predicted clusters and the true labels, adjusted for chance (range: -1 to 1). | The most reliable metric for aligning unsupervised clusters with true classes. |
| **Jaccard Index** | External | Measures the similarity between two sets (clusters vs. labels). | Useful for pairwise comparison to see if images of a true class are grouped into the same cluster. |
| **Homogeneity** | External | Measures if each cluster contains only members of a single class (range: 0 to 1). | Indicates if the clusters are "pure" (e.g., a cluster with only "candy" images). |
| **Completeness** | External | Measures if all members of a given class are assigned to the same cluster (range: 0 to 1). | Verifies that a snack category is not fragmented across multiple clusters. |
| **V-Measure** | Mixed | The harmonic mean of Homogeneity and Completeness. | Provides a single score that balances both cluster purity and exhaustiveness, useful for quick model comparison. |
| **Silhouette Score** | Internal | Measures how similar an object is to its own cluster compared to other clusters (range: -1 to 1). | A key internal metric to validate cluster structure without using labels and to identify poorly defined clusters. |
| **AMI** (Adjusted Mutual Information) | External | Measures the agreement between clusters and labels, adjusted for chance (0 = random, 1 = perfect). | A good alternative to ARI, especially for imbalanced datasets like SNACK. |