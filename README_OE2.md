# OE2 — Manufacturing Quality Control

A Python notebook exploring statistical distributions and manufacturing data.

## Topics Covered
- Poisson distribution for simulated daily defect counts
- Normal distribution and Z-scores for simulated component dimensions
- Chi-square goodness-of-fit tests
- SECOM semiconductor manufacturing data analysis
- Pass/Fail comparison using Cohen's d and an independent two-sample t-test

## Requirements
- Python 3
- Jupyter Notebook
- NumPy, pandas, Matplotlib, Seaborn, SciPy

Install the required libraries:

```bash
pip install numpy pandas matplotlib seaborn scipy jupyter
```

## Run
Open `OE2_Manufacturing_Instructor.ipynb` in Jupyter Notebook or Google Colab and run the cells in order.

## Dataset Note
The defect-count and component-dimension examples use synthetic teaching data. The SECOM dataset is used for the real manufacturing sensor analysis. Ensure the SECOM data file is available at the path specified in the notebook.

## Note
SECOM results show associations and do not establish that a sensor causes manufacturing failure.
