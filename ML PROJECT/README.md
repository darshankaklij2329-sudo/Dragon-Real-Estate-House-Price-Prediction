# Dragon Real Estate – House Price Prediction

A beginner-level machine learning project that explores housing data and predicts the median house value (`MEDV`) using regression algorithms in Python.

## Project overview

The project uses the Boston Housing dataset (506 records) and includes data exploration, visualisation, train/test splitting, missing-value handling, feature scaling, model training, cross-validation and evaluation.

## Technologies

- Python
- Jupyter Notebook
- Pandas and NumPy
- Matplotlib
- Scikit-learn
- Joblib

## Repository structure

```text
Dragon-Real-Estate-House-Price-Prediction/
├── Data.csv
├── Dragon Real Estate.ipynb
├── Dragon.joblib
├── Model Usage.ipynb
├── housing data.txt
├── housing names.txt
├── Outputs from different models.txt
├── README.md
└── requirements.txt
```

## Setup and run

1. Install Python 3.9 or later.
2. Clone or download this repository.
3. Open a terminal in the project folder.
4. (Recommended) Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   ```

   Windows PowerShell:

   ```powershell
   .venv\Scripts\Activate.ps1
   ```

   macOS/Linux:

   ```bash
   source .venv/bin/activate
   ```

5. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

6. Start Jupyter:

   ```bash
   jupyter notebook
   ```

7. Open `Dragon Real Estate.ipynb` and run the cells from top to bottom. Keep `Data.csv` in the same folder as the notebook because the notebook reads it using `pd.read_csv("Data.csv")`.

## Models compared

The saved model-comparison notes report these 10-fold cross-validation RMSE results:

| Model | Mean RMSE | Standard deviation |
|---|---:|---:|
| Decision Tree Regressor | 5.04 | 1.05 |
| Linear Regression | 4.48 | 0.98 |
| Random Forest Regressor | 3.33 | 0.66 |

Lower RMSE indicates lower prediction error. In the recorded comparison, Random Forest performed best.

## Important note about the saved model

`Dragon.joblib` contains the trained Random Forest estimator. The notebook applies a preprocessing pipeline (median imputation and standard scaling) before calling the estimator, but the current notebook saves only the estimator to `Dragon.joblib`, not the preprocessing pipeline. Therefore, new raw housing rows must be passed through the same fitted preprocessing pipeline before prediction. The `Model Usage.ipynb` example uses already-standardised feature values; it is not a raw-input prediction workflow.

For a more reusable version, update the training notebook to save the complete preprocessing-and-model pipeline together, then load that pipeline for predictions.

## Dataset note

The supplied `housing names.txt` describes the Boston Housing dataset and its `MEDV` target. This is a historical educational dataset; its use has ethical and methodological limitations, so it should not be treated as a suitable basis for real-world housing valuation or lending decisions.

## Current project scope

This repository contains a Jupyter Notebook-based learning project. It does not currently include a web application or user interface.
