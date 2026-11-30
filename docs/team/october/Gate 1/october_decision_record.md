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