# Feature Descriptors

Features are measurable properties of an image (like color, texture, or shapes) that help the clustering algorithms group similar images together. This project compares six different descriptors.

## 1. HIST (Color Histogram)
*   **Function**: `compute_gray_histograms()`
*   **Description**: Measures the distribution of pixel intensities across the Red, Green, and Blue channels.
*   **Rationale**: Distinctive color patterns (e.g., colorful packaging) are easy to distinguish. It has a linear computation cost, making it very fast[reference:2].

## 2. HOG (Histogram of Oriented Gradients)
*   **Function**: `compute_hog_descriptors()`
*   **Description**: Divides the image into cells and calculates a histogram of gradient orientations (edges) for each cell.
*   **Rationale**: Excellent for capturing **shape and structure**. It is robust to variations in lighting and contrast due to normalization[reference:3].

## 3. HSV (Hue, Saturation, Value Histogram)
*   **Function**: `compute_hsv_histograms()`
*   **Description**: Uses a color space that separates hue (color type), saturation (intensity), and value (brightness).
*   **Rationale**: Insensitive to lighting changes compared to RGB. It provides a more precise differentiation of color nuances, which is useful for objects with similar colors but different saturations[reference:4].

## 4. SIFT (Scale-Invariant Feature Transform)
*   **Function**: `compute_sift_descriptors()`
*   **Description**: Detects "keypoints" (points of interest) in an image and computes a descriptor vector around each one.
*   **Rationale**: Highly **robust to rotations and changes in scale**. It allows for comparing images taken from different angles or distances[reference:5].

## 5. CNN: VGG16
*   **Function**: `compute_cnn_features()`
*   **Description**: A 16-layer Convolutional Neural Network pre-trained on the massive **ImageNet** dataset. We use it without its final classification layer to extract rich features.
*   **Rationale**: Provides **rich, high-level representations** of images (textures, shapes, objects) and is generally very accurate and robust[reference:6].

## 6. CNN: ResNet50
*   **Function**: `compute_resnet50_features()`
*   **Description**: A 50-layer CNN that uses **residual connections** (shortcut connections) to avoid the vanishing gradient problem in very deep networks.
*   **Rationale**: Its more advanced architecture allows it to learn **features that are even richer and more discriminative** than those from VGG16[reference:7].