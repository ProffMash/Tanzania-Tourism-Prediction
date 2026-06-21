# Tanzania Tourism Spending Prediction

Machine learning project for predicting tourist expenditure in Tanzania.

## Overview

This repository contains a notebook-based regression workflow for estimating `total_cost`, the amount a tourist is expected to spend when visiting Tanzania. The project uses historical tourism survey data and evaluates models with Mean Absolute Error (MAE).

## Project Goal

The objective is to build a model that predicts tourist spending based on traveler demographics, trip purpose, travel arrangement, package features, nights stayed, and payment behavior.

## Repository Contents

- `Tanzania_Tourism_Spending_Prediction.ipynb` - main analysis and modeling notebook
- `Train.csv` - training dataset with the target variable `total_cost`
- `Test.csv` - test dataset for generating predictions
- `SampleSubmission.csv` - submission format example
- `VariableDefinitions.csv` - descriptions of the dataset columns
- `submission.csv` - generated prediction file
- `submission_ensemble.csv` - alternate ensemble submission file

## Dataset Summary

The dataset includes fields such as:

- Traveler demographics: `country`, `age_group`, `travel_with`, `total_female`, `total_male`
- Trip details: `purpose`, `main_activity`, `infor_source`, `tour_arrangment`
- Package features: `package_transport_int`, `package_accomodation`, `package_food`, `package_transport_tz`, `package_sightseeing`, `package_guided_tour`, `package_insurance`
- Stay and payment information: `night_mainland`, `night_zanzibar`, `payment_mode`, `first_trip_tz`, `most_impressing`

## Modeling Workflow

The notebook follows a typical end-to-end regression pipeline:

1. Load and inspect the training and test data.
2. Clean and preprocess categorical and numeric features.
3. Encode categorical variables and prepare the feature matrix.
4. Train and compare multiple regression models.
5. Tune selected models with cross-validation / grid search.
6. Generate final predictions for the test set.
7. Save the results in submission format.

Models used in the notebook include:

- Linear Regression
- Ridge Regression
- Lasso Regression
- Random Forest Regressor
- Gradient Boosting Regressor
- XGBoost Regressor

## Requirements

The notebook uses standard data science libraries such as:

- `pandas`
- `numpy`
- `matplotlib`
- `seaborn`
- `scikit-learn`
- `xgboost`

## How To Run

### In Google Colab

1. Open `Tanzania_Tourism_Spending_Prediction.ipynb` in Colab.
2. Mount Google Drive if your data is stored there.
3. Update the `DATA_PATH` variable in the notebook if needed.
4. Run the notebook cells from top to bottom.
5. Use the generated `submission.csv` for evaluation or submission.

### Locally

1. Install the required Python packages.
2. Place `Train.csv`, `Test.csv`, and the other data files in the project folder.
3. Open and run the notebook in Jupyter, VS Code, or another notebook environment.

## Output

The final notebook section writes predictions to `submission.csv`. An additional file, `submission_ensemble.csv`, is also included in the repository.
