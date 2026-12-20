# Tutorials for An Introduction to Statistical Learning

The james.islr package provides interactive tutorials on statistical
learning: regression, classification, resampling, regularization,
nonlinear models, trees, support vector machines, deep learning,
survival analysis, unsupervised learning, and multiple testing.

## Details

A collection of interactive tutorials, one per chapter, accompanying *An
Introduction to Statistical Learning, with Applications in R* by Gareth
James, Daniela Witten, Trevor Hastie, and Robert Tibshirani. Tutorials
are built with the learnr2 package: Quarto documents rendered to static
web pages. Students do the work in their own `analysis.qmd`, using AI,
and submit evidence of each step.

## Tutorials

- **Introduction** (introduction): Chapter 1 — supervised and
  unsupervised learning, regression and classification, notation, the
  Wage and Smarket data

- **Statistical Learning** (statistical-learning): Chapter 2 — the
  function f, prediction and inference, parametric and non-parametric
  fits, training and test MSE, the Bayes classifier, K-nearest
  neighbors, the bias-variance trade-off

- **Linear Regression** (linear-regression): Chapter 3 — simple and
  multiple regression, standard errors and F-tests, collinearity,
  prediction intervals, dummy variables, interactions, residual and
  leverage plots, the Credit and Carseats data

- **Classification** (classification): Chapter 4 — logistic regression,
  LDA, QDA, naive Bayes, confusion matrices and ROC curves, Poisson
  regression

- **Resampling Methods** (resampling-methods): Chapter 5 — validation
  set approach, LOOCV and its leverage shortcut, k-fold
  cross-validation, the bootstrap for a portfolio weight and for
  regression standard errors

- **Linear Model Selection and Regularization** (model-selection):
  Chapter 6 — best subset and stepwise selection, Cp, BIC, adjusted
  R-squared, cross-validation, ridge regression, the lasso, PCR, and PLS

- **Moving Beyond Linearity** (moving-beyond-linearity): Chapter 7 —
  polynomial regression, step functions, regression and natural splines,
  smoothing splines, local regression, generalized additive models for
  regression and classification, the Boston and Wage data

- **Tree-Based Methods** (tree-based-methods): Chapter 8 —
  classification and regression trees, pruning, bagging, random forests,
  boosting, and BART

- **Support Vector Machines** (support-vector-machines): Chapter 9 —
  hyperplanes, maximal margin classifier, support vector classifier and
  cost, polynomial and radial kernels, cross-validation with tune(),
  one-versus-one classification, gene expression data

- **Deep Learning** (deep-learning): Chapter 10 — single-layer neural
  networks, cross-entropy, weight decay, autoregression and nonlinear
  autoregression, with CNNs, RNNs and document classification described

- **Survival Analysis and Censored Data** (survival-analysis): Chapter
  11 — censoring, Kaplan-Meier curves, the log-rank test, Cox
  proportional hazards, concordance

- **Unsupervised Learning** (unsupervised-learning): Chapter 12 —
  principal components analysis, scaling, proportion of variance
  explained, matrix completion, hierarchical clustering and linkage,
  K-means clustering

- **Multiple Testing** (multiple-testing): Chapter 13 — Type I and II
  errors, family-wise error rate, Bonferroni and Holm, false discovery
  rate and Benjamini-Hochberg, re-sampling p-values

## Running Tutorials

To run a tutorial, use:
`learnr2::run_tutorial(name = "tutorial_name", package = "james.islr")`

## See also

Useful links:

- <https://learnr2-tutorials.github.io/james.islr/>

- <https://github.com/learnr2-tutorials/james.islr>

- Report bugs at
  <https://github.com/learnr2-tutorials/james.islr/issues>

## Author

**Maintainer**: David Kane <dave.kane@gmail.com>
([ORCID](https://orcid.org/0000-0002-6660-3934)) \[copyright holder\]
