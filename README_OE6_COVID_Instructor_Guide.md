# OE6 – COVID-19 Data Analysis and Integrated Statistical Modelling

This instructor notebook presents a worked case study of COVID-19 trends using country-level time-series data from **Our World in Data (OWID)**. India is used as the suggested example country.

## Topics Covered
- Loading and preparing the OWID COVID-19 dataset
- Data-quality checks and descriptive statistics
- Comparing cumulative and daily case counts
- Seven-day moving averages
- Correlation between daily cases and deaths
- Simple linear regression and interpretation of results
- Instructor notes, discussion prompts and assessment guidance

## Requirements
Python 3, Jupyter Notebook, and the following libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

## Run
1. Open `OE6_COVID_Instructor_Guide.ipynb` in Jupyter Notebook or JupyterLab.
2. Run the cells in order.
3. Ensure you have an internet connection to load the OWID dataset, or download the CSV and configure the notebook's `DATA_PATH` for local use.

**Note:** The analysis is intended for teaching and statistical exploration. Correlation and the example regression do not establish causation.
