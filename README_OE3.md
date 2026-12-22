# OE3 — House Price Prediction using Regression Analysis

A Python notebook demonstrating correlation analysis and simple linear regression using an Ames Housing dataset subset.

## Topics Covered
- Exploratory data analysis and missing-value inspection
- Pearson and Spearman correlation
- Simple linear regression using least-squares formulas
- House-price predictions and residuals
- SSE, SST, R², MSE and RMSE
- Regression and residual visualizations

## Dataset
The notebook uses `train.csv` (2,051 rows and 81 columns), expected at:

```text
datasets/raw/oe3_house_pricing/train.csv
```

Update the data path in the notebook if your folder structure is different.

## Requirements
- Python 3
- Jupyter Notebook
- NumPy, pandas, Matplotlib, Seaborn

Install the required libraries:

```bash
pip install numpy pandas matplotlib seaborn jupyter
```

## Run
Open `OE3_House_Price_Instructor_Notebook.ipynb` in Jupyter Notebook or Google Colab and run the cells in order.

## Note
This is a simple one-predictor regression exercise. It demonstrates association and prediction, not causation, and does not include a train/test evaluation.
