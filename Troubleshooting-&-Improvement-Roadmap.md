# Troubleshooting & Improvement Roadmap

## 🛠 Troubleshooting

### TensorFlow and Python Version Incompatibility
TensorFlow 2 is only compatible with **Python 3.8 through 3.11**. If you have a newer version, you must create a virtual environment with a compatible Python version (as done with the `.venv` folder).

### PowerShell Execution Policy (Windows)
When trying to activate the virtual environment on Windows, you may get an error like `... cannot be loaded because running scripts is disabled on this system.`
**Solution**: Open PowerShell as Administrator and run:
```powershell
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
```
Type Y to confirm. This allows locally created scripts to run.

### Dashboard Excel File Errors
If the dashboard fails to load with errors related to Excel files, it likely means the pipeline results are corrupted or incomplete.

Solution: Delete all files inside the src/donnees/ folder and re-run the pipeline (python pipeline.py), then relaunch the dashboard.

## 🚀 Improvement Roadmap

This project provides a solid baseline, but there are several avenues for future improvement.

### 1. Alternative Clustering Algorithms
* OPTICS: Better suited for data with clusters of varying densities, which might be present in the SNACK dataset.
* Expectation-Maximization (EM): Using a Gaussian Mixture Model (GMM) does not assume spherical clusters (like KMeans/KMedoids) and can capture more complex shapes.

### 2. Better Feature Extraction
* Other CNNs: Explore newer architectures like EfficientNet or Vision Transformers (ViT) for potentially richer features.
* Fine-Tuning: Instead of using pre-trained models as-is, fine-tune a CNN on the SNACK dataset for better domain-specific features.

### 3. Deeper Analysis
* Additional Metrics: Incorporate other internal metrics like the Davies-Bouldin or Calinski-Harabasz index.
* Qualitative Analysis: Systematically review the images in each cluster to understand the common failure modes of the algorithm.