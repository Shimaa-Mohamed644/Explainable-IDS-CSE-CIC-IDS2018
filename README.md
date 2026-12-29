# Explainable Machine Learning-Based Network Intrusion Detection Using CSE-CIC-IDS2018

## Project Overview
This repository contains the final research notebook for our study on explainable machine learning-based network intrusion detection using the CSE-CIC-IDS2018 dataset.

The study focuses on three main aspects:
- Multiclass network intrusion detection.
- Explainable AI (XAI) for interpreting model predictions.
- Severity-aware alert prioritization.

## Dataset
The experiments use a selected four-day subset of the CSE-CIC-IDS2018 dataset, covering eight classes: Benign and seven attack classes.

The dataset is not included in this repository.

**Dataset source:** [CSE-CIC-IDS2018 – Canadian Institute for Cybersecurity](https://www.unb.ca/cic/datasets/ids-2018.html)

## Machine Learning Models
The study evaluates four machine learning models:
- Random Forest (RF)
- XGBoost
- LightGBM
- Multilayer Perceptron (MLP)

## Explainable AI
The notebook uses the following explainability techniques:
- SHAP
- LIME
- Permutation Feature Importance

The analysis includes feature importance, explanation agreement, and explanation stability.

## Severity Assessment and Alert Prioritization
The proposed framework includes:
- Severity assessment based on Confidentiality, Integrity, Availability, and Unauthorized Access (C/I/A/U).
- An Improved Prioritization Score (IPS) combining model confidence, attack severity, explanation reproducibility, and validation precision.
- Comparative ranking evaluation, sensitivity analysis, and ablation studies.

The severity scores are researcher-assigned and have not been independently expert-validated.

## Repository Contents
- `Final Notebook NIDS .ipynb` – The final research notebook containing the extended analysis, proposed improvements, experiments, and diagnostic evaluations.

**Note:** The baseline implementation notebook and generated experiment artifacts are not included in this repository.

## Requirements
The notebook uses Python and the following main libraries:
- NumPy
- Pandas
- Scikit-learn
- XGBoost
- LightGBM
- TensorFlow
- SHAP
- LIME
- Matplotlib
- Seaborn
- PyArrow
- Joblib

## Reproducibility and Execution
The notebook is provided for reviewing the final research implementation and analysis.

Running the complete notebook requires previously generated baseline models, preprocessing objects, predictions, and other experiment artifacts. These files are not included in this repository.

The notebook also requires access to the relevant prepared dataset and the expected artifact directory structure. Therefore, the repository does not provide a fully standalone, end-to-end reproduction package.

## Authors
- Shimaa Mohamed Taha
- Shahd El-Khateeb Mohamed
- Ali Salah Ali
  
Department of Information Technology, Faculty of Computers and Artificial Intelligence, Beni-Suef University, Egypt.
