EcoTrack — CO₂ Emissions Prediction (Country + Year → Emissions)

A compact, production‑ready pipeline to train, evaluate, and forecast annual CO₂ emissions per country using a Ridge regression model with One‑Hot country encoding + year as features.

✅ Works with scikit‑learn ≥ 1.2 (uses sparse_output=True in OneHotEncoder)
✅ Jupyter‑friendly and script‑friendly
✅ Saves metrics, plots, model .pkl, and next‑year predictions for every country

1) Overview

Goal: Learn a simple mapping from (Entity, Year) → Annual CO₂ emissions.

Why: Establish a clean baseline for EcoTrack that you can later extend with richer features (population, GDP, grid intensity, etc.) and more powerful models.

What you get:

Trained model co2_emissions_model.pkl

Evaluation metrics (R², MAE) in prediction_metrics.json

Plots: actual vs predicted, residuals

future_predictions_<NEXT_YEAR>.csv for every country

2) Dataset

CSV used:
C:\Users\sagni\Downloads\Eco Track Personal Carbon Footprint Optimizer\archive\annual-co2-emissions-per-country.csv

Expected columns (auto‑detected):

Entity (country/region name)

Year

Annual CO₂ emissions

If your schema differs, the script auto-detects columns by name. If detection fails, set them manually in the code.

Attribution (recommended if using OWID data):
“CO₂ and Greenhouse Gas Emissions” by Our World in Data. Licensed under CC BY 4.0.

3) Requirements
pip install pandas scikit-learn matplotlib joblib


If you use a virtual environment on Windows:

python -m venv .venv
.\.venv\Scripts\activate
pip install pandas scikit-learn matplotlib joblib

4) Project Structure (suggested)
Eco Track Personal Carbon Footprint Optimizer/
├─ archive/
│  └─ annual-co2-emissions-per-country.csv
├─ prediction/
│  └─ (optional: put the script here)
├─ README.md
└─ (script file, e.g., train_predict_co2.py)


You can keep the script at the root as well—paths in the code point to your Windows directories.

5) Usage
A) Run in Jupyter

Open a notebook.

Paste the entire script (from the assistant’s message) into a cell and run it.

Figures will render inline and be saved to disk.

B) Run as a Python script

Save the script as train_predict_co2.py in your project folder.

Run:

python train_predict_co2.py

6) Paths & Outputs

Input CSV:

C:\Users\sagni\Downloads\Eco Track Personal Carbon Footprint Optimizer\archive\annual-co2-emissions-per-country.csv


Outputs Folder:

C:\Users\sagni\Downloads\Eco Track Personal Carbon Footprint Optimizer\


Files written:

prediction_metrics.json — R²/MAE and year ranges

actual_vs_predicted.png — aggregated mean Actual vs Predicted for test years

residuals.png — residuals (Actual - Predicted) over test years

co2_emissions_model.pkl — trained Ridge model (pipeline with preprocessing)

future_predictions_<NEXT_YEAR>.csv — per‑country predictions for the next year

detected_columns.json — column names auto‑detected from your CSV

7) How It Works

Auto‑detect columns (Entity, Year, Annual CO₂ emissions) in a case/spacing‑robust way.

Type coercion & cleaning (numeric Year/emissions, drop NA rows).

Time‑based split: first ~80% of years → Train, last ~20% → Test.

Preprocessing:

OneHotEncoder(handle_unknown="ignore", sparse_output=True) for Entity.

Pass through Year as numeric.

Model: Ridge(alpha=1.0) for speed & robustness.

Evaluation: R², MAE on train & test.

Artifacts: save metrics, plots, model .pkl.

Forecast: predict emissions for next year for every country in the dataset.

8) Reproducibility Notes

The split is time‑based, ensuring realistic forward prediction.

Ridge has no stochasticity; if you later switch to random forests/GBMs, set random_state for reproducibility.

If you add more features (e.g., Code, population, GDP), include them in the ColumnTransformer.

9) Extending the Baseline

Features: Add population, GDP, energy mix, electricity CO₂ intensity.

Models: Try RandomForestRegressor, XGBRegressor, or LightGBM.

Targets: Predict per‑capita emissions; predict multi‑year horizons.

Evaluation: Add MAPE, RMSE; cross‑validate on rolling windows.

10) Troubleshooting

Error: TypeError: OneHotEncoder.__init__() got an unexpected keyword argument 'sparse'
Cause: scikit‑learn ≥ 1.2 replaced sparse with sparse_output.
Fix: Use OneHotEncoder(handle_unknown="ignore", sparse_output=True) (already in this script).

KeyError on columns

Print the columns (print(df.columns)) and manually set year_col, emiss_col, entity_col in the script.

Plots didn’t show in Jupyter

They’re still saved to disk. To show inline, ensure:
![Confusion Matrix Heatmap](heatmap_correlations.png) 
import matplotlib.pyplot as plt
# In classic Jupyter:
# %matplotlib inline
Author

SAGNIK PATRA
