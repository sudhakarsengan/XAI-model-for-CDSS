# CAD-XAI: Explainable AI-based Clinical Decision Support System for Coronary Artery Disease Diagnosis

## Overview
This repository contains the implementation and supporting resources for an explainable artificial intelligence (XAI) framework for coronary artery disease (CAD) diagnosis using cardiac magnetic resonance imaging (CMRI).

## Key Features
- Medical image preprocessing
- Modified Grad-CAM (MG-WCAM) based segmentation
- SHAP-based feature selection
- Transformer-aided Deep Neural Network (T-DNN) classification
- Explainable predictions for clinical decision support

## Repository Structure
```
.
├── notebooks/
│   └── CAD_XAI.ipynb
├── data/
├── models/
├── outputs/
│   ├── segmentation/
│   ├── explanations/
│   └── predictions/
├── figures/
├── docs/
└── README.md
```

## Methodology
1. Image preprocessing
2. MG-WCAM segmentation
3. SHAP feature selection
4. Transformer-assisted deep neural network
5. CAD prediction
6. Explainability analysis

## Dataset
The framework is designed for publicly available multiparametric cardiac MRI datasets. Follow the original dataset license before redistribution.

## Requirements
- Python 3.11+
- PyTorch
- OpenCV
- NumPy
- scikit-image
- SHAP
- scikit-learn
- matplotlib
- pandas
- torchvision

Install:
```bash
pip install -r requirements.txt
```

## Usage
```bash
jupyter notebook notebooks/CAD_XAI.ipynb
```

## Results
Expected outputs:
- Segmentation masks
- SHAP explanations
- CAD predictions
- Performance metrics (Dice, IoU, Pixel Accuracy, Accuracy, MCC)

## Citation
If you use this repository, please cite the associated research article.

## License
Recommended: MIT License for source code.
