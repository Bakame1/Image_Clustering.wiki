# Results & Analysis

After running the full pipeline, we compared the performance of all algorithm-descriptor combinations. The key findings are summarized below.

## Overall Performance

The results clearly show that **deep learning features (CNN and ResNet) outperform classical descriptors** across the board.

*   **Best Combination**: **KMeans with ResNet50 features** achieved the highest scores on almost all metrics, particularly the AMI score.
*   **Deep Learning Dominance**: The two CNN-based features (VGG16 and ResNet50) were at least **65% superior** to classical features on the AMI score when using KMeans.
*   **Classical Descriptors**: **HOG and SIFT** performed poorly, often with negative or near-zero Silhouette scores, indicating poorly defined clusters. **HSV** was the best among the classical descriptors, and **HIST** was also better than HOG/SIFT.
*   **Algorithm Comparison**: **KMeans** generally produced the highest overall scores (especially AMI) compared to KMedoids.

## Detailed Breakdown

### KMeans Results
*   **ResNet50** dominated all metrics, including a strongly positive Silhouette score.
*   **VGG16** was the second-best descriptor.
*   The gap between deep learning and classical features was most pronounced with this algorithm.

### KMedoids Results
*   **ResNet50** again led the performance, but its overall scores (including AMI) were lower than with KMeans.
*   **VGG16** performed noticeably worse under KMedoids compared to KMeans.

**Conclusion**: The best performing model for this image clustering task is **KMeans combined with ResNet50 feature extraction**.