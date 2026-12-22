# Statistical Hypothesis Testing & Visualization

A Python Jupyter notebook demonstrating five core statistical hypothesis tests and their visualizations using `numpy`, `scipy.stats`, and `matplotlib`.

## Tests Included

| Test | Description | Key Result | Conclusion ($\alpha = 0.05$) |
| :--- | :--- | :--- | :--- |
| **One-Sample t-Test** | Tests sample mean ($\bar{x} = 72.6667$, $s = 4.3970$, $df = 11$) against $\mu_0 = 70$ | $t = 2.1009$, $p = 0.0595$ | Fail to reject $H_0$ |
| **Two-Sample t-Test** | Compares the means of two independent samples | $t = 2.8649$, $p = 0.0103$ | Reject $H_0$ |
| **Paired t-Test** | One-tailed test on blood pressure before/after (mean diff $= -7.1000$) | $t = -22.5780$, $p = 0.0000$ | Reject $H_0$ |
| **Chi-Square Goodness of Fit** | Checks dice fairness ($df = 5$, critical value $= 11.0705$) | $\chi^2 = 5.1600$, $p = 0.3967$ | Fail to reject $H_0$ |
| **Chi-Square Test of Independence** | Evaluates vaccine vs. infection ($df = 1$, Cramér's $V = 0.2252$) | $\chi^2 = 20.2800$, $p = 0.0000$ | Reject $H_0$ |

## Visualizations
* $t$-distribution vs. Normal $Z$ distribution
* Paired $t$-test before/after comparison chart
* Chi-Square Goodness of Fit observed vs. expected bar chart

## Requirements
```bash
pip install numpy scipy matplotlib
```

## Usage
Open and run the notebook in Jupyter Notebook, JupyterLab, or VS Code to view the calculations and generated plots.