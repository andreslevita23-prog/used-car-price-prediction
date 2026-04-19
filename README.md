# Used Car Price Prediction

## Business Objective
This project estimates the market value of used cars from technical and listing attributes. The business goal is to help a used-car marketplace deliver faster and more consistent pricing guidance for sellers, improve listing quality, and support pricing decisions with a data-driven benchmark.

The analysis compares several regression models and evaluates them not only by predictive accuracy, but also by operational tradeoffs such as training time and inference speed.

## Main Asset
- Notebook: [notebooks/used_car_price_prediction.ipynb](notebooks/used_car_price_prediction.ipynb)

## Methodology
The project follows a practical modeling workflow:

1. Load and inspect the used-car dataset.
2. Perform light data cleaning to remove invalid target values and implausible records.
3. Engineer a small set of derived features such as vehicle age.
4. Split the dataset into train, validation, and test partitions.
5. Establish a baseline with linear regression.
6. Evaluate progressively more powerful models:
   - Decision Tree Regressor
   - Random Forest Regressor
   - LightGBM
   - CatBoost
7. Compare RMSE, training time, and prediction time.
8. Recommend the best model for deployment depending on business constraints.

## Models Evaluated

### Baseline: Linear Regression
Provides a simple and interpretable benchmark for pricing accuracy.

### Decision Tree Regressor
Captures nonlinear interactions with a relatively transparent structure.

### Random Forest Regressor
Improves robustness and predictive power through tree ensembling, at a higher computational cost.

### LightGBM
A gradient boosting model optimized for structured data and efficiency.

### CatBoost
A boosting model designed to work particularly well with categorical variables and minimal preprocessing.

## Results Summary
According to the comparison reported in the notebook:

- Linear Regression: RMSE `3075.68`
- Decision Tree: RMSE `1985.31`
- Random Forest: RMSE `1659.26`
- LightGBM: RMSE `1555.83`
- CatBoost: RMSE `1601.46`

The two boosting methods outperform the rest of the candidates by a clear margin.

## Final Recommendation
The recommended model is **LightGBM** when the business priority is maximum predictive accuracy.

Why:
- It achieves the lowest RMSE among all tested models.
- It significantly improves on linear, tree-based, and bagging baselines.
- It offers strong performance for structured tabular data with categorical features.

If training efficiency is more important than absolute minimum error, **CatBoost** is a very strong alternative because it remains close in RMSE while reducing training cost substantially.

## Reproducibility
The original dataset used in this project, `car_data.csv`, was provided through TripleTen and is **not included in this repository**.

Because of that, the notebook cannot be executed end-to-end unless the dataset is supplied locally.

### Expected dataset locations
The notebook is configured to look for the dataset in these locations:

1. `data/car_data.csv`
2. `car_data.csv`
3. `/datasets/car_data.csv`

Recommended local placement for this repository:

- `data/car_data.csv`

## Dependencies
The notebook requires:

- `pandas`
- `numpy`
- `matplotlib`
- `scikit-learn`
- `lightgbm`
- `catboost`

## Current Execution Status
The notebook structure is clean and the code compiles correctly. In the current repository state, full execution is blocked only by the missing `car_data.csv` dataset.

## Notes
- The notebook was cleaned and rewritten for portfolio presentation.
- Tutor comments, checklist cells, and academic review blocks were removed.
- The modeling logic was preserved, with only compatibility and reproducibility adjustments applied.
