
<!-- README.md is generated from README.Rmd. Edit ONLY this file if you need to make a change in README.md. But, after you edit it, you run `rmarkdown::render("README.Rmd")` in order to create the new README.md, which is the thing which is actually used. -->

# An Introduction to Statistical Learning Tutorials

<!-- badges: start -->

[![R build
status](https://github.com/learnr2-tutorials/james.islr/workflows/R-CMD-check/badge.svg)](https://github.com/learnr2-tutorials/james.islr/actions)
<!-- badges: end -->

Package website: <https://learnr2-tutorials.github.io/james.islr/>

## About this package

**james.islr** is a collection of tutorials, one per chapter,
accompanying [*An Introduction to Statistical Learning, with
Applications in R*](https://www.statlearning.com) (2nd edition, 2021) by
Gareth James, Daniela Witten, Trevor Hastie, and Robert Tibshirani.
Students work through each chapter’s ideas in R, using AI to build an
analysis in their own Quarto document. Built with
**[learnr2](https://github.com/PPBDS/learnr2)**: each tutorial is a
Quarto document rendered to a static web page.

The book’s text is not openly licensed, so the tutorials restate its
ideas in their own words and copy no text, code, or figures from it. The
whole package is MIT licensed.

## Installation

Install the development version from [GitHub](https://github.com/) with:

``` r
remotes::install_github("learnr2-tutorials/james.islr", dependencies = TRUE)
```

This also installs **learnr2** from CRAN and every package the tutorials
use. Rendering a tutorial requires the [Quarto
CLI](https://quarto.org/docs/get-started/). The tutorials assume
students have done the *Whole game* tutorials of
[**wickham.r4ds**](https://github.com/learnr2-tutorials/wickham.r4ds)
(Chapters 1 to 8) and the regression tutorials of
[**ismay.moderndive**](https://github.com/learnr2-tutorials/ismay.moderndive),
or the equivalent.

## Suggested paths

The book suggests no particular path. Its chapters build on each other,
so the tutorials are best done in order. There is one tutorial per
chapter.

## Tutorials

The recommended way to launch tutorials is with the [R Tutorials
extension for VS
Code](https://open-vsx.org/extension/PPBDS/vscode-r-tutorials), which
lists every installed tutorial and lets you start one with a click.

As a backup, you can launch a tutorial from the R console with
`learnr2::run_tutorial()`, providing the short name of the tutorial and
the package name.

    learnr2::run_tutorial(name = "introduction",
                         package = "james.islr")

The tutorials are being written, one per chapter, in the book's order. Each is listed here when it is added.

- *Introduction* ("introduction"). Chapter 1: supervised and unsupervised learning, regression and classification, and the book's notation, through two of the chapter's datasets. The Wage topic finds that average wage levels off between 40 and 60, while 79 men form a separate band above $250,000 at every age from 26 to 66. The Smarket topic finds that in every year from 2001 to 2005 the S&P 500 rose more often after a down day than after an up day. <!-- 1 -->
- *Statistical Learning* ("statistical-learning"). Chapter 2: the unknown function f, prediction and inference, parametric and non-parametric fits, training and test error, the Bayes classifier, and K-nearest neighbors. The College topic finds that private colleges graduate 12.9 points more of their students than public ones, but at the same out-of-state tuition the gap shrinks to about 1 point. The simulated topic finds that KNN's test error is lowest, about 17%, near K = 11, close to the Bayes error rate of 13.5%, while training error falls to zero at K = 1. <!-- 2 -->
- *Linear Regression* ("linear-regression"). Chapter 3: least squares, standard errors, t- and F-tests, dummy variables, interactions, and residual and leverage plots, through two of the chapter's simulated datasets. The Credit topic finds that income goes with higher balances on its own, but with lower balances among customers who have the same credit limit. The Carseats topic finds that sales depend on how far a store's price sits below its competitor's: each $10 adds about 900 seats, and a good shelf adds about 4,900. <!-- 3 -->
- *Classification* ("classification"). Chapter 4: logistic regression, linear and quadratic discriminant analysis, naive Bayes, confusion matrices, ROC curves, and Poisson regression. The Default topic finds that students look riskier only because they carry larger balances, and that four classifiers that flag different customers at 50% trace nearly the same ROC curve (AUC 0.945 to 0.950). The Bikeshare topic finds that the chapter's Poisson model gives weekends and holidays the same rush-hour peaks as working days, though on days off people ride at midday. <!-- 4 -->
- *Resampling Methods* ("resampling-methods"). Chapter 5: the validation set approach, leave-one-out and k-fold cross-validation, and the bootstrap, using polynomial fits of mpg on horsepower in `Auto` and the simulated `Portfolio` returns. The cross-validation topic finds that ten random half-splits disagree by several units of MSE and pick five different best degrees, while ten runs of 10-fold CV barely move and all pick degree 7, only 0.2 to 0.6 below the quadratic. The bootstrap topic finds that 100 bootstrap quadratic fits agree within about 1 mpg near 100 horsepower but spread over 4 mpg at both ends, where cars are few, and that all of them turn upward near 190 horsepower. <!-- 5 -->
- *Linear Model Selection and Regularization* ("model-selection"). Chapter 6: best subset and stepwise selection, Cp, BIC, adjusted R², and 10-fold cross-validation on the Hitters salaries, finding that two predictors (Hits and CRBI) come within one standard error of the best ten-predictor model. Then ridge regression, the lasso, PCR and PLS on the same folds, where every method reaches about the same error and the lasso at the one-standard-error λ keeps 6 of 19 predictors, led by career RBIs. <!-- 6 -->
- *Moving Beyond Linearity* ("moving-beyond-linearity"). Chapter 7: polynomials, step functions, regression and natural splines, smoothing splines, local regression, and generalized additive models, with cross-validation choosing how flexible each fit is. The Boston topic finds that nitrogen oxides fall steeply out to a distance of about 6 from the employment centers and then level off, and that a degree-10 polynomial invents a rise past 10.7 that a natural spline avoids. The Wage topic finds that, in 2009, a man aged 40 to 65 with an advanced degree had an 11% to 16% chance of earning over $250,000, while a high-school graduate's chance stayed under 1%, and almost nobody under 30 had any chance at all. <!-- 7 -->
- *Tree-Based Methods* ("tree-based-methods"). Chapter 8: regression and classification trees, pruning by cross-validation, bagging, random forests, boosting, and BART. The orange juice topic prunes a classification tree to four leaves, which shows that loyalty to Citrus Hill decides most purchases and that, for customers in the middle band of loyalty, a price gap of 5 cents tips the choice. The Boston topic finds that every tree ensemble beats both linear regression and a single tree, but the 11 test tracts whose values were capped at $50,000 cause a quarter to a half of each model's error. <!-- 8 -->
- *Support Vector Machines* ("support-vector-machines"). Chapter 9: hyperplanes, the maximal margin and support vector classifiers, cost, and kernels, fit with **e1071**. The simulated-data topic finds that degree-2 polynomial and radial kernels trace a known circular boundary (8 and 22 of 800 test errors), while a linear kernel misclassifies 318. The gene-expression topic finds that on the Khan tumor data, from a cost of 0.001 up, a linear SVM separates all 63 training samples and misclassifies the same 2 of 20 test samples. <!-- 9 -->
- *Deep Learning* ("deep-learning"). Chapter 10: neural networks with one hidden layer, cross-entropy and weight decay, and lagged predictors for a time series. The Caravan topic finds that a 5-unit network beats logistic regression on test customers only with heavy weight decay (test cross-entropy 0.200 against 0.221), and that ridge or lasso logistic regression nearly matches it (0.203). The NYSE topic finds that a neural network forecasts daily trading volume no better than a linear autoregression with the day of the week (test R² 45.4% against 46.0%). <!-- 10 -->
- *Survival Analysis and Censored Data* ("survival-analysis"). Chapter 11: censoring, Kaplan-Meier curves, the log-rank test, and Cox's proportional hazards model. The BrainCancer topic finds that diagnosis, not sex, separates the patients: half of those with a high-grade glioma died within 11 months, while estimated survival with a meningioma stayed above 65% for six years. The Publication topic finds that `impact` leaks the outcome, and that once trials with a clinical endpoint are separated from the rest, positive trials were published sooner (hazard ratio about 1.75). <!-- 11 -->
- *Unsupervised Learning* ("unsupervised-learning"). Chapter 12: principal components analysis, scaling, the proportion of variance explained, and hierarchical and K-means clustering. The USArrests topic finds that Southern states combine high arrest rates with rural populations and sit below the rest of the country on the second component. The NCI60 topic finds that two of the seven breast cancer cell lines group with the melanomas under complete linkage, K-means and PCA alike. <!-- 12 -->
- *Multiple Testing* ("multiple-testing"). Chapter 13: Type I errors, the family-wise error rate and the false discovery rate, the Bonferroni, Holm and Benjamini-Hochberg procedures, and a re-sampling p-value. The simulated topic, where the true nulls are known, finds that Bonferroni and Holm hold the family-wise error rate to 2.6% while Benjamini-Hochberg holds the false discovery rate to 2.5% and finds more than five times as many real effects. The Fund topic finds that 129 of Benjamini-Hochberg's 146 discoveries are among the first 200 of 2,000 simulated managers, and that half of the discoveries trailed the market. <!-- 13 -->
