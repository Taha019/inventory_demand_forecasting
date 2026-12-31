# Inventory Demand Forecasting using Machine Learning

A machine learning project that analyzes and forecasts store-item sales using historical demand data. The notebook includes data loading, feature engineering, exploratory data analysis, outlier removal, and comparison of several regression models.

## Dataset

The project uses `store_demand.csv`, containing four columns:

| Column | Description |
|---|---|
| `date` | Sales date in `YYYY-MM-DD` format |
| `store` | Store identifier |
| `item` | Item identifier |
| `sales` | Units sold |

## Notebook Workflow

1. Load the dataset with pandas.
2. Extract year, month, and day features from `date`.
3. Create weekend, weekday, month-cycle, and Indian holiday features.
4. Explore sales patterns and correlations.
5. Remove sales records with values greater than or equal to 140.
6. Split the data into training and validation sets.
7. Standardize numerical features.
8. Train and compare regression models using mean absolute error.

## Models Compared

- Linear Regression
- Lasso Regression
- Ridge Regression
- Decision Tree Regressor
- Random Forest Regressor
- HistGradientBoosting Regressor
- XGBoost Regressor

## Requirements

- Python 3
- pandas
- NumPy
- Matplotlib
- Seaborn
- scikit-learn
- XGBoost
- holidays
- Jupyter Notebook or JupyterLab

Install the dependencies with:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost holidays jupyter
```

## Getting Started

1. Clone or download this repository.
2. Open a terminal in the project directory.
3. Start Jupyter:

```bash
jupyter notebook
```

4. Open `Inventory_Demand_Forecasting_using_Machine_Learning.ipynb` and run the cells from top to bottom.

> Run the notebook from the project directory so that `store_demand.csv` is resolved correctly.

## Evaluation Metric

The models are evaluated using **Mean Absolute Error (MAE)**, which measures the average absolute difference between actual and predicted sales.

## Project Files

- `Inventory_Demand_Forecasting_using_Machine_Learning.ipynb` — complete analysis and model-training workflow
- `store_demand.csv` — historical store-item sales data
- `README.md` — project documentation
