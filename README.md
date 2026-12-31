# Eucalyptus Tree Height – Statistical Modeling

## Project Overview

Undergraduate mathematics project (L3) completed at Université Paris-Saclay in April 2024, in collaboration with Hafsa Bouchachia.

The objective is to estimate the height of eucalyptus trees from their trunk circumference measured at 1.30 m, which is much easier to measure than height.

## Mathematical Methods

- Simple and multiple linear regression
- Ordinary least squares (OLS) estimation
- Maximum likelihood estimation
- Student's t-test for model selection
- Confidence intervals (95% and 99%)
- Cochran's theorem
- Gauss-Markov theorem (BLUE property of OLS)

## Models

**Simple linear regression:**

$$Y = \beta_1 + \beta_2 x + \varepsilon$$

**Multiple linear regression:**

$$Y = \beta_1 + \beta_2 x + \beta_3 \sqrt{x} + \varepsilon$$

## Key Results

- Sample of about 1,400 trees (trunk circumference and height).
- Student's t-test on β₃: T ≈ 16.52, so H₀: β₃ = 0 is rejected at the 5% level.
- The multiple regression model including √x fits the data better than the simple linear model.

## Repository Contents

- `projet2.ipynb`: regression code and plots (Python)
- `Projet_L3_regression_eucalyptus.pdf`: project report (in French, revised version)

## Technologies

Python, NumPy, pandas, Matplotlib, Jupyter Notebook

## Data Availability

The dataset (`Eucalyptus.csv`: trunk circumference and height of about 1,400 eucalyptus trees) was provided as part of the course and is not included in this repository. The notebook keeps its saved outputs (plots), so the results can be viewed without rerunning the code.

## Authors

- Yasmine Oulebsir
- Hafsa Bouchachia

Université Paris-Saclay – Mathematics, 2024

