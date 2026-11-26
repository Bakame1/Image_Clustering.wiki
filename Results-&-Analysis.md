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

<img width="910" height="533" alt="image" src="https://github.com/user-attachments/assets/59652f74-1099-413e-90b9-64654661cd1a" />

<img width="760" height="411" alt="image" src="https://github.com/user-attachments/assets/85053b98-fb92-49c3-893c-44568d4c7f57" />

### KMedoids Results
*   **ResNet50** again led the performance, but its overall scores (including AMI) were lower than with KMeans.
*   **VGG16** performed noticeably worse under KMedoids compared to KMeans.

<img width="912" height="536" alt="image" src="https://github.com/user-attachments/assets/d5cb5a3b-efa2-4a28-b8fe-741242165bfb" />

<img width="933" height="523" alt="image" src="https://github.com/user-attachments/assets/519cd161-a4f8-4688-973b-bcd22aacda28" />

**Conclusion**: The best performing model for this image clustering task is **KMeans combined with ResNet50 feature extraction**.