# Predictive Maintenance for Medical Refrigerators
# Overview

This project addresses the shift from reactive maintenance (fixing medical refrigerators after failures) to predictive maintenance using machine learning techniques. It was developed as a final-year academic project in collaboration with a real-world healthcare service provider.

We used historical service, calibration, and operational data of refrigerators storing temperature-sensitive medications, aiming to predict future failures and allow preventive action.

# Problem Statement

Medical refrigerators are critical in maintaining the efficacy of medicines. Failures in these systems can lead to substantial financial and clinical damage. Traditionally, maintenance is performed reactively (after a failure). This project aims to build a predictive model that will identify potential failures in advance.

# Data Sources

We used two datasets:

Union_Data.xlsx — Combined and cleaned dataset for the first phase of the project.

combined data for evaluation.xlsx — Dataset built from updated service, calibration, and asset files used in the second phase (model validation).

These datasets were built from raw Excel files:

Files with earlier timestamps (e.g., December 2024) were used in the first phase.

Files with later timestamps (2025) were used in the evaluation phase.

The notebook איחוד הנתונים החדשים.ipynb was used to combine and preprocess the data, and the same logic was used for both phases.

File Structure

File Name

# Description

הכנת הנתונים ובדיקה ראשונית של .ipynb

Initial data analysis and evaluation of SVM and Random Forest classifiers.

עונתיות.ipynb

Time series exploration: identifies and visualizes seasonal patterns.

הנדסת פיצ'רים.ipynb

Builds and transforms features for modeling (e.g., time since last service).

בדיקת_המודל_על_נתוני_ינואר_עד_אפריל_2025.ipynb

Applies the trained model to a new, unseen dataset from 2025 to evaluate real-world performance.

איחוד הנתונים החדשים.ipynb

Merges the raw Excel files into a unified dataset. Used for both project phases.

Union_Data.xlsx

Final dataset for model training (Phase 1).

combined data for evaluation.xlsx

Final dataset for model validation (Phase 2).

Active כיולים ...xlsx

Raw data — calibration records.

Active מקררים ...xlsx

Raw data — refrigerator asset inventory.

Active קריאות שרות ...xlsx

Raw data — service calls and failures.

# Setup Instructions

To run the project locally:

Clone this repository.

Install Python dependencies:

pip install pandas scikit-learn matplotlib seaborn

Open the notebooks in Jupyter or VS Code with Jupyter extension.

Run the notebooks in the following order:

איחוד הנתונים החדשים.ipynb

הכנת הנתונים ובדיקה ראשונית של .ipynb

עונתיות.ipynb

הנדסת פיצ'רים.ipynb

בדיקת_המודל_על_נתוני_ינואר_עד_אפריל_2025.ipynb

# Results Summary

The best-performing model was based on Random Forest.

The evaluation on 2025 data showed the model generalizes well to new periods.

Feature importance analysis confirmed that service and calibration delays are strong predictors.
