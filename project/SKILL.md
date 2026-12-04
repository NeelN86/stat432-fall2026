---
name: gbm-report
description: Fit, tune, evaluate, and interpret a histogram gradient-boosting model (classification or regression) on a user-supplied dataset, and write a short report. Use only when the user explicitly invokes gbm-report by name.
disable-model-invocation: true
---

# Gradient-boosting analysis

## Inputs (from the user's message)

Data file, response, task (classification or regression), predictor columns and their types, an optional grouping column (for example, subject, artist, or site), and a seed (default 432). Ask once if the response or task is unclear.

## Rules

- Hold out a test set before any tuning and touch it once, after the final settings are chosen.
- Every number in the report must come from output printed in this run.
- If a grouping column is given, keep each group entirely in one split, in both the test split and the CV folds. Say why grouping matters for the question.

## 1. Prepare the data

- Report n, p, the response distribution, missing values, and duplicate rows or IDs.
- Remove exact duplicates and rows whose response is contradictory across duplicates, and say how many.
- Do not scale or transform predictors: trees do not need it. Store numeric predictors as floating point (partial-dependence tools reject integer columns). Missing values may stay, since the model handles them natively.
- Declare nominal predictors as categorical (`categorical_features`) rather than coding them as numbers.

## 2. Split

- Test set: 20%, stratified by the response for classification, grouped if a group column exists.
- Tuning: 5 folds on the training set (stratified and grouped as above). Reuse the same folds for every setting and for the baselines.

## 3. Fit and tune `HistGradientBoostingClassifier` or `HistGradientBoostingRegressor`

- Grid: `learning_rate` in {0.03, 0.05, 0.1} by `max_leaf_nodes` in {7, 15, 31}, with `l2_regularization` = 1. Leave other settings at their defaults and list them.
- Number of iterations: fit up to 600 iterations with `early_stopping=False`, and use the staged predictions to record the CV loss (log loss or squared error) at every 25 iterations.
- Select with a one-standard-error rule. Find the lowest mean CV loss and its SE across folds. Among settings within one SE of it, choose the fewest leaves, then the largest learning rate (fewest iterations). Report the minimum-loss setting too. Report CV accuracy and macro-F1 (classification) or RMSE (regression) alongside it.
- Extend the grid once, and say so, only if the minimum-loss setting is on an edge and no interior setting is within one SE. If the chosen iteration count equals the cap, raise the cap to 1,200 for that setting.
- Baselines on the same folds, scored by the same CV loss with its SE: the majority class or the mean, and a linear model (multinomial logistic regression or ridge, on standardized predictors).
- If the linear model's CV loss is within one SE of the boosted model's, say that the data show little nonlinear structure and recommend the linear model as the final model. Report both models on the test set.

## 4. Evaluate once on the test set

- Classification: accuracy, macro-F1, log loss, a row-normalized confusion matrix, and per-class precision and recall. Regression: RMSE, MAE, and R².
- Give a 95% bootstrap interval for the main metric, resampling groups if a group column exists (otherwise rows), with 1,000 resamples.
- Compare with the baselines. State the gap to the CV estimate.

## 5. Interpret

- Permutation importance on the test set (10 repeats; the drop in the main metric), with its spread.
- Partial dependence for the top three or four predictors, on the probability scale for classification (per class; use the brute-force method with predicted probabilities, not the default log-odds), computed on at most 3,000 sampled training rows.
- Note correlated predictors that can share or hide importance. Describe associations, never causes.

## 6. Report: two printed pages at most

Sections:

1. Data and split (3 sentences).
2. Tuning (2 sentences, plus a heat map of CV loss over the grid with the chosen cell marked).
3. Test results table (the model and baselines; main metric, interval, secondary metrics).
4. One figure combining the confusion matrix (or residuals against fitted values) and permutation importance.
5. Partial dependence figure.
6. Findings (4 sentences).
7. Limitations (2 to 3 sentences).

Use colorblind-safe colors and plain labels. Save the script, a results CSV, and the figures next to the report.

## Before finishing

Check that:

- the test set was used once,
- folds were shared and grouped when required,
- the one-SE rule chose the setting (and any edge extension was justified),
- partial dependence is on the probability scale,
- the bootstrap resampled the right unit, and
- every number in the text matches the output.
