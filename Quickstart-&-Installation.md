# Quickstart & Installation

This page provides the essential steps to get the SNACK Image Clustering pipeline running.

## 1. Prerequisites

*   **Python 3.8 to 3.11**. TensorFlow 2 is not compatible with newer versions (e.g., Python 3.12+).
*   A dataset of images. We recommend using the validation set from the [SNACK dataset](https://huggingface.co/datasets/Matthijs/snacks/tree/main).

## 2. Installation

You have two options to set up the environment.

**Option A: Using pip directly (if you have a compatible Python version)**
```bash
pip install -r requierements.txt
``

**Option B: Using the provided virtual environment (.venv)**
This is the recommended approach, especially on Windows.

```bash
# Navigate to the project root directory
.venv\Scripts\activate         # On Windows
source .venv/bin/activate      # On Linux or macOS

# If libraries are not installed correctly, run pip:
pip install -r requierements.txt
```

>Note for Windows Users: If you get a "running scripts is disabled" error, you need to change your PowerShell execution policy. See the [Troubleshooting](https://troubleshooting-&-improvement-roadmap/) page for the solution.

## 3. Data Preparation

1. Download the images.
2. Place them in the following directory structure: src/images/testRegroupe/<class_name>/. For example, a path to an apple image would be src/images/testRegroupe/apple/00341c3c5825fc7e.jpg.
3. (Optional) Verify that PATH_DATA in src/constant.py points to your image directory.

## 4. Running the Pipeline
This step extracts features, runs all clustering models, and saves the results to the src/donnees/ folder.

```bash
cd src
python pipeline.py
```

## 5. Launching the Dashboard
After the pipeline has finished, you can explore the results interactively.
```bash
# Still inside the 'src' directory
streamlit run dashboard.py
```
