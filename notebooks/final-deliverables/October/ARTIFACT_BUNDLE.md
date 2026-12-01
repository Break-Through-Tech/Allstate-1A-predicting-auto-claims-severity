# October Artifact Bundle: Model Development

October turned the September handoff into a modeling contract, froze the split, set the constant baselines, compared model families, and selected the top-75 CatBoost model for November. Each gate's bundle lists its artifacts with owner, reviewer, status, commit, and review record.

**Bundle checked at commit:** `cd892a6` (branch `ragib/issue-63`)

| Gate | What it settled | Bundle | Review status |
|---|---|---|---|
| Gate 1 | Modeling contract, split `OCT-SPLIT-001`, preprocessing and experiment plans | [`Gate 1/ARTIFACT_BUNDLE.md`](Gate%201/ARTIFACT_BUNDLE.md) | Complete; issues closed |
| Gate 2 | Constant baselines; leakage-safe preprocessing | [`Gate 2/ARTIFACT_BUNDLE.md`](Gate%202/ARTIFACT_BUNDLE.md) | Complete; Gate 2 approved |
| Gate 3 | Model comparison, feature selection, final model and features | [`Gate 3/ARTIFACT_BUNDLE.md`](Gate%203/ARTIFACT_BUNDLE.md) | Complete; issues closed |
| Gate 4 | Independent review, model decision, October report, November handoff | [`Gate 4/ARTIFACT_BUNDLE.md`](Gate%204/ARTIFACT_BUNDLE.md) | Technical review and handoff approvals recorded; Issues #47 and #48 open |

## Canonical October deliverables

| Deliverable | Canonical artifact |
|---|---|
| Reproducible model pipeline | [`Gate 3/final_model_pipeline.ipynb`](Gate%203/final_model_pipeline.ipynb), with preprocessing from [`Gate 2/leakage-safe-model-inputs/preprocessing_pipeline.py`](Gate%202/leakage-safe-model-inputs/preprocessing_pipeline.py) |
| Model comparison and feature-selection evidence | [`Gate 3/final_model_comparison_results/`](Gate%203/final_model_comparison_results/), [`Gate 3/controlled_model_comparison/model_comparison_results/`](Gate%203/controlled_model_comparison/model_comparison_results/), [`catboost_feature_selection_cv.csv`](../../liam-stapley/model_experiment_outputs/catboost_feature_selection_cv.csv) |
| Model selection decision | [`Gate 4/decision_record.md`](Gate%204/decision_record.md) |
| Fitted model and selected features | [`final_top75_catboost_model.cbm`](../../liam-stapley/model_experiment_outputs/final_top75_catboost_model.cbm), [`final_catboost_features.csv`](../../liam-stapley/model_experiment_outputs/final_catboost_features.csv) |
| October report | [`Gate 4/october_model_development_report.md`](Gate%204/october_model_development_report.md) |
| Reproduction instructions | [`Gate 4/reproducing_results.md`](Gate%204/reproducing_results.md) |

## Comes from September, feeds into November

- Inputs: the [September handoff](../September/ARTIFACT_BUNDLE.md) (source, target, MAE metric, recommendations OCT-001 to OCT-009).
- Outputs: [`Gate 4/november_handoff.md`](Gate%204/november_handoff.md) and the frozen model and features above, which the November final evaluation scores once on the protected test partition.
