# OE4 — Student Performance Analysis

A Python notebook analysing student mathematics performance using statistical tests, correlation and regression.

## Dataset
Uses the UCI Student Performance dataset, specifically `student-mat.csv`.

- Target: `G3` (final mathematics grade, 0–20)
- Selected variables: study time, absences, previous failures, parental education and grades.

Place the dataset at:

```text
../datasets/student-performance/student-mat.csv
```

The notebook reads the file using a semicolon (`;`) delimiter. Update the path in the notebook if your folder structure differs.

## Topics Covered
- Exploratory data analysis and visualisation
- Hypothesis testing: t-tests and Chi-square test
- Confidence intervals and Cohen's d
- Pearson and Spearman correlation
- Simple and multiple linear regression
- Model evaluation using R², MSE and RMSE
- Regression diagnostics

## Requirements
- Python 3
- Jupyter Notebook
- NumPy, pandas, Matplotlib, Seaborn, SciPy, Statsmodels, scikit-learn

Install dependencies:

```bash
pip install numpy pandas matplotlib seaborn scipy statsmodels scikit-learn jupyter
```

## Run
Open `OE4_Analyse_Student_Performance.ipynb` in Jupyter Notebook or Google Colab, ensure the dataset path is correct, and run the cells in order.

## Note
This is an exploratory analysis of the dataset. Statistical association does not establish causation, and the regression models have limited predictive performance.
