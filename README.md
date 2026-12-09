# Discrete Probability Distributions — Binomial, Poisson & Geometric

This notebook is a small hands-on exploration of three important discrete probability distributions: **Binomial, Poisson, and Geometric**. It uses Python to calculate probabilities, understand basic statistical measures, and visualise how each distribution behaves.

The aim is to connect the mathematical concepts with practical Python implementation, rather than just looking at the formulas.

## What's covered?

### 1. Binomial Distribution
The Binomial distribution is used when we want to find the probability of getting a certain number of successes in a fixed number of independent trials.

In this notebook, the parameters are:
- Number of trials (`n`): 20
- Probability of success (`p`): 0.35

The notebook calculates the mean, variance, second moment, and skewness. It also finds:
- The probability of getting at most 10 successes.
- The probability of getting exactly 7 successes.

A PMF (Probability Mass Function) bar chart is plotted to show the distribution, along with its mean.

### 2. Poisson Distribution
The Poisson distribution is useful for modelling the number of times an event occurs within a fixed interval, when events happen at a constant average rate.

The notebook explores four values of lambda (`λ`): **1, 3, 5, and 10**. For each value, it:
- Finds the theoretical mean.
- Generates 5,000 random observations.
- Calculates the mean of the simulated observations.

A graph compares the Poisson PMFs for the different lambda values.

### 3. Geometric Distribution
The Geometric distribution describes the number of trials needed to get the first success.

The example uses a probability of success (`p`) of **0.3**. It calculates:
- The mean number of trials.
- The probability that the first success happens on the first trial.
- The probability that the first success takes more than 5 trials.

A PMF bar chart is also included to visualise the probabilities.

## Tools and Libraries

The notebook is written in Python and uses the following libraries:

- **NumPy** — for numerical operations and random simulations.
- **Matplotlib** — for creating graphs and visualisations.
- **SciPy** — for probability distributions and statistical calculations.

## Getting Started

### Requirements
Make sure Python and Jupyter Notebook (or JupyterLab) are installed.

Install the required libraries using:

```bash
pip install numpy matplotlib scipy notebook
```

### Run the notebook
1. Download or clone this repository.
2. Open a terminal in the project folder.
3. Start Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

4. Open `2_prog.ipynb` from the Jupyter interface.
5. Run the cells in order to view the calculations and graphs.

## Project File

| File | Description |
|---|---|
| `2_prog.ipynb` | Jupyter Notebook containing the Python code, calculations, simulations, and visualisations for all three distributions. |

## A Note on the Results

The Binomial and Geometric sections use the parameter values specified in the notebook. The Poisson section also includes random simulations, so the simulated means may vary slightly each time the notebook is run. A fixed NumPy random seed is set at the beginning to make the simulation reproducible when the cells are run in the same order.

---

This notebook is intended as a learning exercise for understanding discrete probability distributions and seeing how they can be explored using Python.
