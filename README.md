# Eucalyptus Tree Height – Statistical Modeling

## Project Overview

Undergraduate mathematics project completed at
Université Paris-Saclay in April 2024.

The objective is to estimate eucalyptus tree height
from trunk circumference using statistical regression.

## Mathematical Methods

- Simple and multiple linear regression
- Ordinary least squares estimation (OLS)
- Maximum likelihood estimation
- Student's t-test and model selection
- Confidence intervals (95% and 99%)
- Cochran's theorem
- Gauss-Markov theorem

## Models

**Simple linear regression:**

$$Y = \beta_1 + \beta_2 x + \varepsilon$$

**Multiple linear regression:**

$$Y = \beta_1 + \beta_2 x + \beta_3\sqrt{x} + \varepsilon$$

## Key Results

- The original report describes a sample of 1,428 trees.
- The reported Student's t-statistic is approximately 16.52.
- The null hypothesis is rejected at the 5% significance
  level, supporting the inclusion of the square-root term.

## Technologies

Python, NumPy, pandas, Matplotlib, Jupyter Notebook.

## Data Availability

The original Eucalyptus.csv dataset is no longer available.
The notebook retains the original regression code and plots.
The numerical results and exact sample size cannot
currently be independently reproduced.

## Authors

- Yasmine Oulebsir
- Hafsa Bouchachia

Université Paris-Saclay – Mathematics, 2024.

