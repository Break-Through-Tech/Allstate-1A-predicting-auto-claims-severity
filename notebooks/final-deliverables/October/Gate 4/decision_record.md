# Gate 4 Model Selection Decision

## November test result (Issue #61, 2026-11-30)

The November final evaluation (Issue #58, PR #68) scored the frozen top-75 CatBoost model once on the 28,248 protected test claims. PR #68 has not merged and the Gate 2 approval is not yet recorded, so these figures are pending review. Test MAE is 1,141.57, 41.86% below the training-mean constant (1,963.45) and 36.80% below the training-median constant (1,806.35). That is 0.46% above validation MAE (1,136.34) and inside the CV mean ± 2 SD range (1,139.20 to 1,167.96).

This decision held. The candidate was frozen under Issue #57 and evaluated
without refitting, tuning, or changing features. It becomes the final model once
Gate 2 is approved. The limitations below still apply; the protected test
partition has now been used once.

Sources: `notebooks/final-deliverables/November/Gate 2/final_evaluation_results/final_evaluation_summary.md` (PR #68); [Issue #58 report](../../../../docs/team/november/Gate%202/final_evaluation_report.md).

## Provisional November Candidate

The provisional November candidate is the top-75-feature `CatBoostRegressor`.

Configuration:

- MAE loss
- depth 8
- learning rate 0.08
- maximum 500 iterations
- seed 42
- 75 selected predictors

Five-fold training CV MAE: 1,153.58  
CV SD: 7.19

Validation MAE: 1,136.34

Mean baseline validation MAE: 1,962.92  
Median comparator validation MAE: 1,805.09

The candidate outperforms both constant predictors on the same validation claims.

## Limitations

- September EDA used the full labeled dataset.
- Later feature ranking used validation observations for permutation and SHAP importance.
- The validation partition therefore is not fully independent of the broader modeling process.
- The protected test partition remains unused and is reserved for later evaluation.
- The p99 loss segment contains only 279 validation claims.
- Anonymous predictors limit semantic interpretation.

## Gate 4 Decision

The October artifact bundle is complete and reproducible, no blocking modeling defect remains, and the top-75 CatBoost model is approved as the provisional November candidate pending full-team Gate 4 approval.
