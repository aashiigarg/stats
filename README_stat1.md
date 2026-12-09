# Probability Basics with Python (stat1)

A hands-on notebook that goes through the basics of probability using plain Python, NumPy, Pandas and Matplotlib. It starts with simple warm-ups (means, bar charts) and slowly builds up to coin tosses, dice, conditional probability, the Law of Large Numbers and Bayes' theorem. The idea is to see probability happen on screen instead of just memorising formulas.

## What's covered

**1. Warm-up with NumPy and Pandas**
- Mean and maximum of a small array of marks
- A tiny Pandas DataFrame of student marks, with its mean and a bar chart

**2. Simulating coin tosses and dice**
- Tossing a coin 5 and 10 times with `np.random.choice`
- Estimating P(Head) for 10, 100, 1000 and 10,000 tosses, where the estimate settles near 0.5 as the count grows
- Rolling a die a few times and counting how often each face shows up

**3. Conditional probability and basic rules**
- P(A|B) worked out from counts (e.g. 30 out of 60 students)
- The addition rule: P(A ∪ B) = P(A) + P(B) − P(A ∩ B)
- A small interactive cell that asks you for P(A) and P(B)
- A cricket and football example using overlap counts

**4. Sample spaces with `itertools`**
- All 8 outcomes of three coin tosses, giving P(3 heads) = 0.125 and P(at least 1 head) = 0.875
- Single die events: even numbers, odd numbers, and numbers ≥ 3
- All 36 outcomes of two dice:
  - P(sum is 7) ≈ 0.167
  - P(sum > 8) ≈ 0.278
  - P(both dice show the same number) ≈ 0.167
  - P(at least one 6) ≈ 0.306

**5. Law of Large Numbers**
- Simulates 10,000 coin tosses and plots the running proportion of heads on a log scale, with the theoretical 0.5 as a reference line

**6. Bayes' theorem**
- A medical test example: 2% of people have the disease, the test catches 95% of real cases, and it gives a false positive 4% of the time
- Total chance of a positive test is about **5.82%**
- Chance you actually have the disease given a positive test is only about **32.65%**, which surprises most people the first time they see it

## Running it

You'll need Python 3 and a few libraries:

```bash
pip install numpy pandas matplotlib
```

Then open `stat1.ipynb` in Jupyter or Google Colab and run the cells in order:

```bash
jupyter notebook stat1.ipynb
```

`itertools` is part of the standard library, so there's nothing extra to install.

## Heads-up: a couple of cells need small fixes

While going through the notebook I noticed two spots that will trip you up if you re-run everything:

- **The "same number on two dice" cell** is missing a closing bracket on the list comprehension line (`twin = [s for s in twoo if s[0]==s[1]` needs a `]` at the end).
- **The Law of Large Numbers plot** calls `plt.axhline(label=...)` without a y value. It should be `plt.axhline(0.5, color="red", linestyle="--", label="Theoretical P(H) = 0.5")`.

A few smaller things worth knowing:

- Some cells use `itertools` without importing it, so run the earlier cells that import it first (or add `import itertools` at the top).
- A few cells don't set a random seed, so your coin and dice numbers will differ slightly from the saved outputs. That's normal.
- The interactive cell uses `input()`, so it will pause and wait for you to type values.
- The last cell is empty and can be deleted.

## Things to take away

- Small samples are noisy. 10 coin tosses can easily give 6 heads, but 10,000 tosses land very close to 50%.
- Counting outcomes in a sample space is the most direct way to get a probability when everything is equally likely.
- Conditional probability is just "probability within a smaller group".
- A positive test result on a rare condition is much less conclusive than it feels, which is exactly what Bayes' theorem shows.

## Tech used

Python · NumPy · Pandas · Matplotlib · itertools

---

Feel free to change the numbers, such as the number of tosses, the disease rate or the test accuracy, and watch how the answers move. That's the quickest way to build real intuition.
