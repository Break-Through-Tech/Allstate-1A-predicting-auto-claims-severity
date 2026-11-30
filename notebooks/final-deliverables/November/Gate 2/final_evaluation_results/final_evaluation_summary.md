# November Gate 2 Final Evaluation Summary

**Model:** frozen top-75 CatBoost (`final_top75_catboost_model.cbm`)
**Evaluated claims:** 28,248 protected-test claims (split `OCT-SPLIT-001`)
**Procedure:** `notebooks/final-deliverables/November/Gate 1/frozen_final_evaluation_plan.md`
**Notebook:** `notebooks/final-deliverables/November/Gate 2/final_evaluation.ipynb`

## Result

| Model | Test MAE | CatBoost improvement | CatBoost improvement (%) |
|---|---:|---:|---:|
| Final top-75 CatBoost | 1,141.5720 | n/a | n/a |
| Training-mean constant (required baseline) | 1,963.4473 | 821.8753 | 41.86% |
| Training-median constant (comparator) | 1,806.3452 | 664.7732 | 36.80% |

On the protected test partition, CatBoost's average absolute error is
1,141.5720 in `loss` units. That is 41.86% lower than
predicting the training mean for every claim, and 36.80% lower than
predicting the training median.

## Comparison with October evidence

| Reference | MAE | Test minus reference | Difference (%) |
|---|---:|---:|---:|
| Five-fold training CV mean (SD 7.1897) | 1,153.5829 | -12.0109 | -1.04% |
| October validation | 1,136.3419 | 5.2301 | 0.46% |

- More than 2% from validation MAE: **no**
- Outside the CV mean plus or minus 2 SD (1,139.2035 to 1,167.9623): **no**

## Loss segments (CatBoost)

Signed error is prediction minus observed `loss`. Frozen training thresholds:
p90 = 6401.738, p99 = 14024.143299999967.

| Segment | Claims | MAE | Mean signed error | Underprediction rate |
|---|---:|---:|---:|---:|
| `ordinary_loss` | 25,424 | 870.3834 | 12.3812 | 46.2% |
| `high_loss` | 2,559 | 2,982.0645 | -2,632.1478 | 86.9% |
| `highest_loss` | 265 | 9,386.3953 | -9,320.5175 | 97.7% |

CatBoost underpredicts most high-loss and highest-loss claims. The
highest-loss segment has only 265 claims,
so its metrics are less stable than the overall result. Per-model segment MAE
and the full CatBoost statistics are in `final_tail_diagnostics.csv`, and the
20 largest errors are in `largest_absolute_errors.csv`.

Negative predictions: 0 (minimum prediction 235.0727).
No clipping was applied.

## Integrity

All 49 required checks passed (`final_evaluation_checks.csv`).
These include the seven frozen input hashes, the partition counts, ID alignment, the
model configuration, the frozen constants and thresholds, finite predictions and
saved prediction order.

## No post-test changes

The saved model was loaded and used for prediction only. No fitting, tuning,
feature selection, threshold change or retraining took place before or after
the test results became visible.

This run replaces the first execution at commit `ffdcb78`
(`final_test_evaluation.ipynb`, outputs in `test_evaluation_outputs/`). Only
the checks and the output step changed, to match the plan's "Planned Gate 2
Outputs." The model, features, constants, thresholds and metric code are
unchanged. The three test MAEs match the first execution (required checks
`*_mae_matches_first_execution_ffdcb78`).

## Limitations

- This is a final internal held-out evaluation. It is not proof of
  future-period, production, first-filing or individual-reserve performance.
- September EDA used the full labeled dataset before the October split was frozen.
- Later permutation and SHAP feature ranking used validation observations.
- Predictors are anonymous; no causal claims are made.
- A single random split does not measure stability over time.
- Highest-loss segment support is small; report its support beside its metrics.

Independent review is recorded separately in `Gate 2/independent_review.md`.
