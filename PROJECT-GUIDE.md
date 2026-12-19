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

- **Reference tutorial:** `inst/tutorials/introduction/`, once written.
  Copy its patterns.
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
  **BART**, **e1071**, **survival**, and **broom**.
- **Deep learning (Chapter 10).** The labs use **torch** (with **luz**),
  which downloads a large library on first use and cannot run at render.
  The tutorial fits small networks with **nnet** (one hidden layer),
  which ships with R, and explains in knowledge drops what torch adds.
  Code we write for torch may be shown in an unevaluated block.
- **Data** comes from **ISLR2**. Students read each help page once
  (`?ISLR2::Wage`). A dataset the book uses that is not in **ISLR2** is
  saved in `data/` with its source in `data/README.txt`.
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

## Departures from the guide

None yet. Record any departure here: name the rule, say what this
package does instead, and why. Mark a known gap that is not yet fixed
*not yet done*.
