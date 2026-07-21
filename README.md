# Heart Disease Risk Prediction

A machine learning tool that estimates a patient's risk of heart disease from routine clinical measurements. Built as a self-contained Jupyter Notebook with an interactive screening form, developed for the WGU C964 Computer Science Capstone.

## Overview

The notebook loads a dataset of 2,283 anonymized patient records, cleans and prepares the data, trains a random forest classifier, and presents an interactive form. A user sets 11 clinical values using sliders and drop-down menus, clicks **Predict Risk**, and receives a prediction along with a probability.

## Model

A **random forest classifier** (scikit-learn) trained on an 80/20 stratified train/test split. A logistic regression model serves as a baseline for comparison.

| Model | Test Accuracy |
|---|---|
| Random Forest | 86.7% |
| Logistic Regression (baseline) | 77.5% |

The random forest achieved 90% recall on the heart disease class, which matters for a screening tool where missing an at-risk patient is the costliest error.

## Files

- `heart_disease_capstone.ipynb` — the application (data pipeline, visualizations, model, and screening form)
- `heart_disease_whole.csv` — the dataset
- `requirements.txt` — required libraries

## Setup

```bash
# From the project folder
python -m venv venv
.\venv\Scripts\python -m pip install --upgrade pip
.\venv\Scripts\python -m pip install -r requirements.txt
.\venv\Scripts\jupyter notebook
```

Open `heart_disease_capstone.ipynb`, then choose **Kernel → Restart Kernel and Run All Cells**. Scroll to the bottom to use the screening tool.

## Tech

Python 3, pandas, NumPy, scikit-learn, matplotlib, seaborn, ipywidgets.

## Note

This tool is a decision aid for qualified medical professionals and is not a substitute for clinical judgment. The dataset is publicly available and contains no personally identifiable information.
