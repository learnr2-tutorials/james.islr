# Project guide: james.islr

`james.islr` is a learnr2 tutorial package with one tutorial per chapter
of *An Introduction to Statistical Learning, with Applications in R*
(2nd edition, 2021), covering statistical learning: regression,
classification, resampling, regularization, nonlinear models, trees,
support vector machines, deep learning, survival analysis, unsupervised
learning, and multiple testing.

## Read first: making-tutorials

The rules for every tutorial live in
**[learnr2-tutorials/making-tutorials](https://github.com/learnr2-tutorials/making-tutorials)**
(locally:
[`../making-tutorials/`](https://learnr2-tutorials.github.io/making-tutorials/)):
its
[guide](https://github.com/learnr2-tutorials/making-tutorials/blob/main/guide.md)
and [style
rules](https://github.com/learnr2-tutorials/making-tutorials/blob/main/style.md).
Read them first. They are the default wherever this file is silent.

This file is the package’s `PROJECT-GUIDE.md`, which the guide requires
of every collection (§1, *The project guide*). It says only what is
specific to this package: its source, what the guide leaves to the
project, and the departures. `CLAUDE.md` only imports it. Both are
build-ignored. When a lesson learned here applies to every collection,
fix it in making-tutorials, not here.

## The source

**[*An Introduction to Statistical Learning, with Applications in
R*](https://www.statlearning.com)** (2nd edition, 2021) by Gareth James,
Daniela Witten, Trevor Hastie, and Robert Tibshirani. The book has no
public source files. Work from its free PDF, which the book’s web site
links. Extracted text (`pdftotext -layout`) is easiest to read and
search, but it garbles some symbols, so check every equation and figure
against the PDF itself. The PDF’s page numbers run 11 ahead of the
book’s.

**License: All rights reserved (Springer). The authors offer a free PDF
on the book’s site.**

**The guide’s *restate* rules apply** (§7, *The source’s license*).
Restate each chapter’s points in our own words. Copy no sentences, no
code, and no figures. A short quotation, in quotation marks and
attributed to the book, is fine where the exact wording matters, but use
it rarely. There is no acknowledgment paragraph: the Introduction’s
first sentence links the book and names the chapter, and the Summary
repeats that link. The tests check that every tutorial links the book.

Check every tutorial with
`python3 tools/overlap.py <tutorial.qmd> <chapter.txt>`, where
`<chapter.txt>` is the chapter’s text extracted from the PDF
(`pdftotext -layout -f <first> -l <last> <book.pdf> <chapter.txt>`, with
the PDF pages from the table below). It lists every run of eight or more
words the tutorial shares with the chapter. Every run it marks `COPIED`
must be rewritten. Common technical phrases (“the residual sum of
squares”) are fine, but whole clauses are not.

Each chapter’s tutorial:

| \# | Directory | Chapter | Book pages | PDF pages |
|----|----|----|----|----|
| 1 | `introduction` | Introduction | 1-14 | 12-25 |
| 2 | `statistical-learning` | Statistical Learning | 15-58 | 26-69 |
| 3 | `linear-regression` | Linear Regression | 59-128 | 70-139 |
| 4 | `classification` | Classification | 129-196 | 140-207 |
| 5 | `resampling-methods` | Resampling Methods | 197-224 | 208-235 |
| 6 | `model-selection` | Linear Model Selection and Regularization | 225-288 | 236-299 |
| 7 | `moving-beyond-linearity` | Moving Beyond Linearity | 289-326 | 300-337 |
| 8 | `tree-based-methods` | Tree-Based Methods | 327-366 | 338-377 |
| 9 | `support-vector-machines` | Support Vector Machines | 367-402 | 378-413 |
| 10 | `deep-learning` | Deep Learning | 403-460 | 414-471 |
| 11 | `survival-analysis` | Survival Analysis and Censored Data | 461-494 | 472-505 |
| 12 | `unsupervised-learning` | Unsupervised Learning | 495-550 | 506-561 |
| 13 | `multiple-testing` | Multiple Testing | 551-596 | 562-607 |

## What this package sets

- **Reference tutorial:** `inst/tutorials/introduction/`. Copy its
  patterns.
- **Students arrive** having done the *Whole game* tutorials of
  [**wickham.r4ds**](https://github.com/learnr2-tutorials/wickham.r4ds)
  (Chapters 1 to 8) and the regression tutorials of
  [**ismay.moderndive**](https://github.com/learnr2-tutorials/ismay.moderndive),
  or the equivalent.
- **The book’s labs are R, but we write our own code.** Lab code is part
  of the book’s text, so it is not copied either. Our answers follow the
  shared code style (style rules §4): tidyverse pipes for data and
  plots, and the modeling packages the labs use, where they are on CRAN
  and fast: **ISLR2** (data), **MASS**, **boot**, **glmnet**, **leaps**,
  **pls**, **splines**, **gam**, **tree**, **randomForest**, **gbm**,
  **BART**, **e1071**, **class** (KNN), **survival**, and **broom**.
- **Deep learning (Chapter 10).** The labs use **torch** (with **luz**),
  which downloads a large library on first use and cannot run at render.
  The tutorial fits small networks with **nnet** (one hidden layer),
  which ships with R, and explains in knowledge drops what torch adds.
  Code we write for torch may be shown in an unevaluated block.
- **Data** comes from **ISLR2**. Students read each help page once
  ([`?ISLR2::Wage`](https://rdrr.io/pkg/ISLR2/man/Wage.html)). A dataset
  the book uses that is not in **ISLR2** is saved in `data/` with its
  source in `data/README.txt`.
- **Regression tables** follow `think.stats`:
  `tidy(fit, conf.int = TRUE) |> select(-statistic) |> knitr::kable(digits = c(0, k, k, 3, k, k))`,
  with k one place finer than the smallest standard error, stated in the
  prompt; then `glance()` for fit statistics.
- **Render time.** Every answer chunk runs in a few seconds. Where a
  method is slow (cross-validation over many models, a forest of many
  trees, BART), use fewer folds, trees, or iterations than the lab, say
  so in a knowledge drop, and keep the book’s conclusion.
- **Random numbers.** Set a seed in every answer chunk that simulates or
  samples, and give the seed in the prompt, so that results can be
  compared. Use the seed the book shows, if any; otherwise 1.
- **Shared data.** A file that several tutorials use ships once, in the
  `data/` of the first tutorial that uses it; a later tutorial downloads
  it from there and copies it in at render, as `think.stats` does (guide
  §6, *Data handling*).
- **The book’s exercises** are not ours (guide §7, *Not its exercises*).

## Patterns from the reference tutorial

- **Book link.** The book has no chapter pages, so the Introduction’s
  first sentence names the chapter in prose:
  `This tutorial covers Chapter N, "Title," of [*An Introduction to Statistical Learning, with Applications in R*](https://www.statlearning.com) (2nd edition) by Gareth James, Daniela Witten, Trevor Hastie, and Robert Tibshirani.`
  The Summary repeats it in the past tense. There is no acknowledgment
  paragraph.
- **Help pages.** One exercise per dataset: “In the R Terminal, run
  [`?ISLR2::Wage`](https://rdrr.io/pkg/ISLR2/man/Wage.html). Copy and
  paste the Description and the Source sections.” Our answer is an
  `{.output}` block. The knowledge drop adds what the page leaves out
  (units, dates).
- **Printing data.** ISLR2 datasets are plain data frames, so an answer
  that prints rows starts with `as_tibble()`.
- **Libraries.** One Introduction chunk loads **tidyverse** and
  **ISLR2**; ISLR2’s first mention links its CRAN page.
- **Notation.** Knowledge drops carry the book’s notation in LaTeX, tied
  to the student’s own output: $`n`$, $`p`$, $`x_{ij}`$, $`x_i`$,
  $`\mathbf{X}`$, $`\mathbf{y}`$, bold for vectors of length $`n`$ and
  for matrices.
- **Leakage.** Name it whenever a column is the outcome in disguise
  (`logwage`, `Today`).
- **Units.** Wage is in thousands of dollars: axes use
  `scales::label_dollar(scale = 1000)`, and prose writes dollars in
  full.
- **`geom_smooth()` message.** The exercise that adds the curve shows
  the message and explains it; the finishing exercise tells the student
  to add `#| message: false`.
- **Topic order.** Print, help page, odd column, summary, counts, rough
  plot, finished plot.
- **Labels.** `## Student Information` (`student-information-1`) and
  `your-answers-1/2`, as in walker.census.
- **Simulated data in its own chunk.** A topic built on simulated data
  makes it, and any train/test split, in a data chunk; the prompt spells
  out the draw order (all of `x1`, then all of `x2`) so every student
  gets the same numbers. A dataset stored as a list (`Khan`) is turned
  into tibbles there too.
- **KNN.** [`class::knn()`](https://rdrr.io/pkg/class/man/knn.html)
  breaks ties, and near-ties, at random, so every KNN chunk sets
  `set.seed(1)` and uses odd K; the prompt says why.
- **Load MASS before the tidyverse**, so that dplyr’s `select()` is not
  hidden; a drop says why.
- **Models with many coefficients** (a Poisson model with month and hour
  terms) may leave out `conf.int = TRUE`, whose profile intervals are
  slow; the prompt says why.

## Discoveries already made

A later tutorial must end its topics on findings not listed here. Add
each tutorial’s findings when it is pushed.

- **Chapter 1.** Wage: average wage levels off between ages 40 and 60;
  79 men form a separate band above \$250,000 (gap from \$227,459 to
  \$256,400), 45 of them with advanced degrees. Smarket: the S&P 500
  rose 56.0% of the time after a down day and 48.0% after an up day, in
  all five years; 2005 had 56.0% up days. NCI60 appears only in a drop.
  Chapter 4 may still fit and compare classifiers on Smarket, and
  Chapter 7 may still fit models to the age curve.
- **Chapter 5.** Auto: ten random half-splits pick five different best
  polynomial degrees, while ten runs of 10-fold CV barely move and all
  pick degree 7, only 0.2 to 0.6 below the quadratic (LOOCV agrees);
  bootstrap standard errors for the straight line run about a sixth
  above the formula’s; 100 bootstrap quadratic fits agree within 1 mpg
  at 100 horsepower, spread over 4 mpg at the ends, and all turn upward
  between 178 and 205 horsepower. Portfolio: α̂ = 0.576, bootstrap SE
  0.0898 (seed 7).
- **Chapter 3.** Credit: income goes with \$6.0 more balance per \$1,000
  on its own but \$7.66 less with limit held fixed; 90 customers (22.5%)
  have a zero balance and the fitted lines dip below zero; limit and
  rating are collinear (r = 0.997). Carseats: Price and CompPrice have
  nearly equal and opposite coefficients, so one price-gap variable fits
  as well (0.0906 thousand seats per dollar of gap; Good against Bad
  shelf 4.86 thousand); no Price × ShelveLoc interaction.
- **Chapter 11.** BrainCancer: diagnosis separates the patients and sex
  does not; half of high-grade glioma patients died within 11 months,
  while meningioma survival stayed above 65% for six years. Publication:
  `impact` leaks the outcome (87 of 88 unpublished trials have impact
  0); the log-rank test of positive results hides the effect because of
  confounding by clinical endpoint, and a Cox model with both gives a
  hazard ratio of about 1.75.
- **Chapter 8.** OJ: a pruned four-leaf tree uses only LoyalCH and
  PriceDiff (a 5-cent gap tips the middle band of loyalty), with test
  error 17.8%. Boston: medv is capped at 50 (16 tracts); test MSE falls
  from 35.3 (single tree) and 27.6 (linear) to 15.9 (BART); the 11
  capped test tracts cause 23% to 55% of each model’s test error and
  explain why bagging’s out-of-bag error is half its test error.
- **Chapter 12.** USArrests: on scaled PCA the South is the only region
  below zero on the second component (rural with high arrest rates).
  NCI60: two breast cancer lines (rows 57 and 58, almost certainly the
  misidentified MDA-MB-435 and MDA-N) group with the melanomas under
  complete linkage, K-means and PCA alike.
- **Chapter 7.** Boston: the 506 tracts share only 81 `nox` readings;
  10-fold CV picks a degree-4 polynomial; `nox` falls steeply out to
  `dis` of about 6, then levels off near 0.41; a degree-10 polynomial
  invents a rise past 10.7 that a natural spline avoids. Wage: an
  additive GAM peaks at age 44, and an advanced degree adds \$62,600 at
  every age; in a logistic GAM without the no-diploma group, the chance
  of earning over \$250,000 is 11% to 16% from 40 to 65 for an advanced
  degree, under 1% for a high-school graduate, and near zero before 30.
- **Chapter 9.** Simulated circle: test errors out of 800 are 318 for a
  linear kernel, 8 for degree-2 polynomial, 22 for radial. Khan: from
  cost 0.001 to 100 the linear SVM is identical (0 training errors, the
  same 2 of 20 test errors, both neuroblastomas called Ewing’s sarcoma);
  with shuffled labels it still makes 0 training errors but 14 of 20
  test errors.
- **Chapter 2.** College: Cazenovia College’s graduation rate is 118%
  (dropped); private colleges graduate 12.9 points more than public
  ones, but at the same out-of-state tuition the gap shrinks to about 1
  point. Simulated two-class data: Bayes error 0.135; KNN test error is
  lowest (about 0.167) near K = 11, while K = 1 has zero training error
  but 0.208 test error.
- **Chapter 6.** Hitters: Mike Schmidt and Terry Kennedy are recorded
  with 1-2 years and about 20 at-bats (data errors, kept); 10-fold CV is
  lowest at 10 predictors but the one-standard-error rule picks Hits and
  CRBI; ridge, lasso, PCR and PLS reach almost the same minimum error;
  the lasso at the one-standard-error λ keeps 6 of 19 predictors, led by
  career RBIs.
- **Chapter 4.** Default: students look riskier only because they carry
  larger balances (the sign flips with balance in the model); logistic
  regression, LDA, QDA and naive Bayes flag different customers at 50%
  but trace nearly the same ROC curve (AUC 0.945 to 0.950). Bikeshare:
  the data cover 2011 only; no hour has zero riders; the linear model
  predicts negative riders in 9.6% of hours; the additive Poisson model
  gives days off the same rush-hour peaks as working days, and an
  hour-by-working-day interaction more than halves its deviance. Weekly
  is unused.
- **Chapter 10.** Caravan: a 5-unit network overfits at low weight
  decay; test cross-entropy is U-shaped in decay, best at 10 (0.200,
  against logistic regression’s 0.221), and ridge or lasso logistic
  regression nearly matches it (0.203). NYSE: a network with the day of
  the week forecasts log volume no better than a linear AR(5) with the
  day (test R² 45.4% against 46.0%); Monday has the lowest average
  volume, against the chapter’s expectation.
- **Chapter 13.** Simulated: Bonferroni and Holm hold the family-wise
  error rate to 2.6% with power about 10%, while Benjamini-Hochberg
  holds the false discovery rate to 2.5% with power 58%. Fund:
  Bonferroni rejects none, Benjamini-Hochberg at q = 0.1 makes 146
  discoveries, 129 of them among managers 1 to 200, and only 72 of the
  146 have a positive mean.

## Departures from the guide

Record any departure here: name the rule, say what this package does
instead, and why. Mark a known gap that is not yet fixed *not yet done*.

- **One chunk per fitted model** (guide §3, one working chunk per
  topic). A topic that compares several models fits each in its own
  chunk (“Start a new chunk that …”), since later chunks reuse the fits
  and `show_file()` shows only the last chunk (`tree-based-methods`).
- **A dataset the chapter does not use, in `deep-learning`** (guide §7,
  *Its data*). Chapter 10’s own classification data (MNIST, CIFAR-100,
  IMDb) are too big to fit at render, and its Hitters example belongs to
  Chapter 6, so the first topic uses `Caravan` (from Chapters 4 and 8 of
  the book). The second topic uses the chapter’s own `NYSE`.
