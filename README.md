# Blood Cell Classification Using Color Space Fusion

A Digital Image Processing (DIP) project that classifies blood cells (RBC, WBC, Platelet) using HSV and LAB color space fusion, achieving 99.38% accuracy on unseen test data.

---

## Overview

Most blood cell classification systems work directly on RGB color space. This project proposes a better approach — converting images to HSV and LAB color spaces, extracting 16 biologically meaningful features, fusing them into a single feature vector, and training a Random Forest classifier. The result is a system that achieves 99.38% accuracy compared to 97.85% with RGB alone — a clear proof that color space fusion improves blood cell discrimination.

---

## Results

| Method | Features | Accuracy |
|--------|----------|----------|
| RGB Only (Baseline) | 6 | 97.85% |
| HSV + LAB Fused (Proposed) | 16 | **99.38%** |
| Improvement | +10 features | **+1.54%** |

### Per Class Performance (Fused Model)

| Cell Type | Precision | Recall | F1-Score | Support |
|-----------|-----------|--------|----------|---------|
| WBC | 1.00 | 0.97 | 0.99 | 71 |
| RBC | 1.00 | 1.00 | 1.00 | 200 |
| Platelet | 0.98 | 1.00 | 0.99 | 54 |
| **Overall** | | | **0.99** | **325** |

---

## Project Pipeline

```
Blood Smear Images (JPEG)
        ↓
   Resize to 128×128
        ↓
   Color Space Conversion
   RGB → HSV + LAB
        ↓
   Feature Extraction
   6 HSV + 6 LAB + 4 GLCM = 16 Features
        ↓
   Feature Fusion (Concatenation)
        ↓
   Random Forest Classifier (100 trees)
        ↓
   Prediction: RBC / WBC / Platelet
```

---

## Image Processing Methods

| Method | Purpose |
|--------|---------|
| Resizing | Uniform 128×128 pixels for all images |
| Color Space Conversion | BGR → HSV and BGR → LAB |
| Channel Statistics | Mean and std per channel |
| Grayscale Conversion | Preparation for texture analysis |
| GLCM Texture Analysis | Capture cell surface texture patterns |

---

## 16 Features

### HSV Features (6)
| Feature | Biological Meaning |
|---------|-------------------|
| H_mean | Average hue — WBC is purple, RBC is pink, Platelet is pale |
| H_std | Hue variation — WBC has uneven nucleus so high variation |
| S_mean | Color depth — WBC is deeply stained, Platelet is faint |
| S_std | Saturation variation inside the cell |
| V_mean | Brightness — Platelet is brightest, WBC nucleus is darkest |
| V_std | Brightness difference between nucleus and cytoplasm |

### LAB Features (6)
| Feature | Biological Meaning |
|---------|-------------------|
| L_mean | Lightness — Platelet is very light, WBC nucleus is very dark |
| L_std | Light to dark variation inside the cell |
| A_mean | Redness — RBC scores highest due to hemoglobin |
| A_std | Redness variation across the cell |
| B_mean | Yellowness — staining chemicals affect each cell differently |
| B_std | Yellow tone variation inside the cell |

### GLCM Texture Features (4)
| Feature | Biological Meaning |
|---------|-------------------|
| Contrast | WBC scores high — dark nucleus next to bright cytoplasm |
| Energy | RBC scores high — smooth uniform surface, no nucleus |
| Homogeneity | Platelet scores high — tiny, smooth, no internal structure |
| Correlation | RBC most regular, WBC least regular due to nucleus shape |

---

## Dataset

**Source:** Blood Cell Images Dataset (Kaggle)

| Split | WBC | RBC | Platelet | Total |
|-------|-----|-----|----------|-------|
| Train | 332 | 500 | 252 | 1,084 |
| Test | 71 | 200 | 54 | 325 |

> RBC images were capped to reduce class imbalance. `class_weight='balanced'` used in Random Forest to handle remaining imbalance.

---

## How the Classifier Works

After extracting 16 features from each image, every image becomes a row of numbers:

```
H_mean  H_std  S_mean  ...  Contrast  Energy  →  Label
128.3   45.2   190.1   ...  312.4     0.02    →  WBC
89.4    12.1   210.3   ...  98.2      0.08    →  RBC
```

Random Forest builds 100 decision trees from 1,084 training rows. Each tree learns patterns from the features. When a new image comes in, all 100 trees vote — the majority vote is the final prediction. Tested on 325 completely unseen images with 99.38% accuracy.

---

## Output Files

| File | Description |
|------|-------------|
| `results/color_spaces.png` | RGB vs HSV vs LAB per cell type |
| `results/scatter_separation.png` | PCA scatter — visual proof of improved separation |
| `results/confusion_matrix.png` | Per class prediction breakdown |
| `results/accuracy_comparison.png` | RGB vs Fused accuracy bar chart |
| `results/feature_importance.png` | Which features matter most |
| `results/sample_predictions.png` | Sample images with predictions |
| `features.csv` | Extracted feature table |

---
---

## Screenshots

### Color Space Conversion

Shows how the same blood cell image appears in different color spaces used for feature extraction.

<p align="center">
  <img src="results/color_spaces.png" width="700">
</p>

---

### PCA Feature Distribution

Visualization of the extracted feature space after HSV + LAB fusion. Better-separated clusters indicate improved discrimination between blood cell types.

<p align="center">
  <img src="results/scatter_separation.png" width="700">
</p>

---

### Confusion Matrix

Performance of the Random Forest classifier on the unseen test dataset.

<p align="center">
  <img src="results/confusion_matrix.png" width="500">
</p>

---

### Accuracy Comparison

Comparison between the baseline RGB feature model and the proposed HSV + LAB fused feature model.

<p align="center">
  <img src="results/accuracy_comparison.png" width="600">
</p>

---

### Feature Importance

Relative importance of the extracted features used by the Random Forest classifier.

<p align="center">
  <img src="results/feature_importance.png" width="700">
</p>

---

### Sample Predictions

Example blood cell images with their predicted classes.

<p align="center">
  <img src="results/sample_predictions.png" width="700">
</p>

---
## Requirements

```bash
pip install opencv-python numpy matplotlib scikit-learn scikit-image pandas seaborn jupyter
```

| Library | Purpose |
|---------|---------|
| opencv-python | Image loading, resizing, color conversion |
| numpy | Array operations |
| scikit-image | GLCM texture feature extraction |
| scikit-learn | Random Forest, evaluation metrics, PCA |
| matplotlib / seaborn | Visualization and plots |
| pandas | Feature table management |

---

## Project Structure

```
blood_cell_project/
├── dataset/
│   ├── train/
│   │   ├── WBC/
│   │   ├── RBC/
│   │   └── PLATELET/
│   └── test/
│       ├── WBC/
│       ├── RBC/
│       └── PLATELET/
├── results/
│   ├── color_spaces.png
│   ├── scatter_separation.png
│   ├── confusion_matrix.png
│   ├── accuracy_comparison.png
│   ├── feature_importance.png
│   └── sample_predictions.png
├── final.ipynb
├── features.csv
└── README.md
```

---

## Key Contribution

The core contribution of this project is proving that **color space fusion beats RGB alone** for blood cell classification. RGB features give 97.85% accuracy. HSV + LAB fused features give 99.38%. The PCA scatter plot visually confirms that fused features create more separated and compact clusters for each cell type — directly demonstrating improved discrimination of RBC, WBC, and Platelet.

---

## Course

Digital Image Processing (DIP)