Features are measurable properties of an image (like color, texture, or shapes) that help the clustering algorithms group similar images together. This project compares six different descriptors.

## 1. HIST (Color Histogram)
*   **Function**: `compute_gray_histograms()`
*   **Description**: Measures the distribution of pixel intensities across the Red, Green, and Blue channels.
*   **Rationale**: Distinctive color patterns (e.g., colorful packaging) are easy to distinguish. It has a linear computation cost, making it very fast.

<img width="1364" height="395" alt="image" src="https://github.com/user-attachments/assets/84457972-1595-418a-bcbc-a18ad4ca7607" />

## 2. HOG (Histogram of Oriented Gradients)
*   **Function**: `compute_hog_descriptors()`
*   **Description**: Divides the image into cells and calculates a histogram of gradient orientations (edges) for each cell.
*   **Rationale**: Excellent for capturing **shape and structure**. It is robust to variations in lighting and contrast due to normalization.

<img width="676" height="351" alt="image" src="https://github.com/user-attachments/assets/592d81f6-ccca-4f01-8d66-bce0158a5681" />

## 3. HSV (Hue, Saturation, Value Histogram)
*   **Function**: `compute_hsv_histograms()`
*   **Description**: Uses a color space that separates hue (color type), saturation (intensity), and value (brightness).
*   **Rationale**: Insensitive to lighting changes compared to RGB. It provides a more precise differentiation of color nuances, which is useful for objects with similar colors but different saturations.

<img width="402" height="399" alt="image" src="https://github.com/user-attachments/assets/1cc41261-36d9-4d11-bc81-79f6749311ea" />

## 4. SIFT (Scale-Invariant Feature Transform)
*   **Function**: `compute_sift_descriptors()`
*   **Description**: Detects "keypoints" (points of interest) in an image and computes a descriptor vector around each one.
*   **Rationale**: Highly **robust to rotations and changes in scale**. It allows for comparing images taken from different angles or distances.

<img width="1277" height="399" alt="image" src="https://github.com/user-attachments/assets/befe4635-68cc-4770-8721-68f438d0fc99" />

## 5. CNN: VGG16
*   **Function**: `compute_cnn_features()`
*   **Description**: A 16-layer Convolutional Neural Network pre-trained on the massive **ImageNet** dataset. We use it without its final classification layer to extract rich features.
*   **Rationale**: Provides **rich, high-level representations** of images (textures, shapes, objects) and is generally very accurate and robust.

<img width="671" height="407" alt="image" src="https://github.com/user-attachments/assets/0d16a1c3-8162-454a-895c-25791031beaa" />

## 6. CNN: ResNet50
*   **Function**: `compute_resnet50_features()`
*   **Description**: A 50-layer CNN that uses **residual connections** (shortcut connections) to avoid the vanishing gradient problem in very deep networks.
*   **Rationale**: Its more advanced architecture allows it to learn **features that are even richer and more discriminative** than those from VGG16.

<img width="1180" height="360" alt="image" src="https://github.com/user-attachments/assets/5a3ac06b-cf62-4166-92ac-ce52272991b8" />
