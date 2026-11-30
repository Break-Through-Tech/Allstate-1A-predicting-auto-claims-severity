# October Decision Record

## September recommendations

| ID | September recommendation | October decision | Handled in | Handling |
|---|---|---|---|---|
| OCT-001 | Test rare-level handling strategies | Experiment | #44, Ragib Nehal (PR #54) | Compare leakage-safe categorical handling strategies using training-only mappings. |
| OCT-002 | Assess near-constant categorical fields | Experiment | #46 experiment O1, Ragib Nehal (PR #56) | Compare retained vs reduced feature sets using held-out MAE. |
| OCT-003 | Test nonlinear models for continuous predictors | Experiment | #45, Junaid Pathan (PR #55); CatBoost/XGBoost extension by Liam Stapley | Include nonlinear/tree-based regression approaches in model comparison. |
| OCT-004 | Address collinearity in linear models | Experiment | #45 Ridge model, Junaid Pathan (PR #55) | Compare retaining correlated predictors, regularization, feature reduction, or other model-specific approaches. No automatic removal. |
| OCT-005 | Establish constant baselines | Required | #43, Ella Zou (PR #52) | Fit mean and median baselines on training data only. |
| OCT-006 | Inspect high-loss performance | Experiment | #45 tail diagnostics (PR #55); #46 error analysis, Ragib Nehal (PR #56) | Supplement overall MAE with severity-stratified error analysis. |
| OCT-007 | Test feature-selection strategies | Experiment | #45 extension (top-75 feature selection), Liam Stapley | Compare feature sets using the same claim-level train/validation/test split. Model-specific preprocessing is allowed. |
| OCT-008 | Preserve interpretability/business usefulness | Required consideration | Team | Consider interpretability alongside predictive performance. |
| OCT-009 | Assess future distribution stability | Deferred | Team | Requires future-period or external data not currently available. |

## Status audit (Issue #61, 2026-11-30)

Owners were left as "TBD" on 2026-10-13 and assigned through the implementation
issues ([comment](https://github.com/Break-Through-Tech/Allstate-1A-predicting-auto-claims-severity/issues/40#issuecomment-6153546000)). The "Handled in"
column above records the issue and pull request where each recommendation was
carried out. Only one team approval of this record (Ragib Nehal, 2026-10-13) is
recorded; the two unchecked approval boxes below were not completed before
Issue #40 closed on 2026-10-17.

### Outcomes

Recorded during the Issue #61 audit from the October Gate 2 and Gate 3 reports
and the November Gate 2 evaluation. Validation MAE is on the 28,248 frozen
validation claims; test figures are from the November final evaluation (PR #68,
not yet merged).

| ID | Outcome | Evidence |
|---|---|---|
| OCT-001 | Partly done. #44 implemented one training-only rule (levels with fewer than 132 training claims pooled; unseen levels routed to the rare bucket or missing code). Alternative rare-level strategies were not compared. The final CatBoost model uses native categorical handling instead. | [#44 report](../Gate%202/leakage-safe-model-inputs.md) |
| OCT-002 | Done for HGB. Removing the 31 near-constant fields (O1) did not improve CV MAE (1,171.51 to 1,172.58) or validation MAE (1,151.24 to 1,152.50), so all 130 predictors were kept for that comparison. | [#46 report](../Gate%203/feature_experiments_report.md) |
| OCT-003 | Done. Tree ensembles beat the linear models: validation MAE 1,290.43 (Ridge), 1,223.51 (Random Forest), 1,151.17 (HGB), 1,136.34 (CatBoost top 75). | [#45 report](../Gate%203/controlled_model_comparison_report.md) |
| OCT-004 | Done for regularization only. Ridge (`alpha=100`) and unregularized linear regression scored almost the same (CV 1,308.55 vs 1,310.31; validation 1,290.43 vs 1,290.13). Reducing correlated pairs (O2) was deferred and not run. | [#45 report](../Gate%203/controlled_model_comparison_report.md) |
| OCT-005 | Done. Training mean 3,038.84 and median 2,115.39 give validation MAE 1,962.92 and 1,805.09. | [#43 report](../Gate%202/reproducible_baselines_report.md) |
| OCT-006 | Done. Every model underpredicts the largest claims. HGB validation MAE at or above p99 was 9,450.11, with all 279 claims underpredicted. On the protected test set, CatBoost MAE in that segment is 9,386.40, with 259 of 265 claims underpredicted. | [#45 report](../Gate%203/controlled_model_comparison_report.md), [#46 report](../Gate%203/feature_experiments_report.md), `November/Gate 2/final_evaluation_results/final_tail_diagnostics.csv` (PR #68) |
| OCT-007 | Done. The top 75 of an aggregate CatBoost ranking matched all 130 predictors (CV 1,159.79 vs 1,160.00, SD about 7); top 30 was worse (1,167.15). The ranking used validation rows, so the choice is validation-informed. Selection inside CV folds (O3) was deferred and not run. | [#45 report](../Gate%203/controlled_model_comparison_report.md) |
| OCT-008 | Carried into November. The presentation describes predictors only as statistically influential and gives them no business meaning. | PR #66 `presentation_content.md` |
| OCT-009 | Still deferred. No future-period or external data was available. | [November handoff](../../../../notebooks/final-deliverables/October/Gate%204/november_handoff.md) |

## Challenge Advisor guidance incorporated

### Feature engineering

Extensive feature engineering is not a primary October priority because the predictor meanings are anonymous.

Primary focus:

- encoding;
- feature selection;
- model choice; and
- model-specific preprocessing.

### Correlated predictors

The team may experiment with:

- retaining correlated predictors;
- dropping one of a pair;
- combining features;
- regularization; or
- dimensionality reduction.

Retaining correlated predictors is acceptable for predictive modeling unless validation evidence suggests otherwise.

### Fair model comparison

All comparable models should use the same claim-level train/validation/test split.

Different models may use different preprocessing or feature-engineering approaches.

### Input-availability decision

The Challenge Advisor previously confirmed that the supplied predictor fields may be assumed to be available at the time of prediction.

Therefore, no unresolved input-timing dependency blocks the first October modeling run.

## Gate reopening rule

An October experiment does not reopen a September gate unless it changes a frozen September artifact, source interpretation, field role, target definition, or evidence conclusion.

New modeling decisions should create a new October modeling-data/model version rather than rewriting September evidence.

## October approval

- [ ] Modeling contract reviewed
- [x] September recommendations triaged
- [x] Challenge Advisor guidance recorded
- [x] Carryover limitations documented
- [x] Initial modeling-data version approved
- [ ] GitHub Projects board updated