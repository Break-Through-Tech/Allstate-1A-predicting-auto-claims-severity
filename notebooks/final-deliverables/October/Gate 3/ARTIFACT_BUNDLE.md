# October Gate 3 Artifact Bundle

**Gate purpose:** Compare model families on the frozen split, test feature-selection options, and fix the final model and its feature list.

**Gate status:** Complete. Issue #46 closed on 2026-11-08 and Issue #45 on 2026-11-10. Both have recorded independent reviews. The selected model is the top-75 CatBoost model, with validation MAE 1,136.34.

**Bundle checked at commit:** `cd892a6` (branch `ragib/issue-63`)

Owner, reviewer, and status values come from the issue reports in [`docs/team/october/Gate 3/`](../../../../docs/team/october/Gate%203/) and from [`Gate 4/independent_review.md`](../Gate%204/independent_review.md). "Commit" is the last commit that changed the file. Some Gate 3 artifacts live in member folders; they are linked, not copied.

## Artifacts

### Controlled model comparison (Issue #45)

| Artifact | Purpose | Owner | Reviewer | Status | Commit / version | Review / decision record |
|---|---|---|---|---|---|---|
| [`task_45_controlled_model_comparison.ipynb`](controlled_model_comparison/task_45_controlled_model_comparison.ipynb) | Original Ridge vs histogram gradient boosting comparison. | Junaid Pathan | Ragib Nehal (2026-11-03) | Complete (issue closed 2026-11-10) | Run `OCT-JP-MODEL-COMPARISON-001`, merged `87c736e` (PR #55); last changed `ddc116d` | [`controlled_model_comparison_report.md`](../../../../docs/team/october/Gate%203/controlled_model_comparison_report.md) |
| [`model_comparison_results/`](controlled_model_comparison/model_comparison_results/) | Model comparison, tuning grid, tail diagnostics, validation predictions, teammate cross-check, and the experiment register with all 22 runs. | Junaid Pathan; extended runs Liam Stapley | Ragib Nehal; extension Ragib Nehal, Jonathan Deng | Complete | `68031da` | [`controlled_model_comparison_report.md`](../../../../docs/team/october/Gate%203/controlled_model_comparison_report.md) |
| [`final_model_comparison.ipynb`](controlled_model_comparison/final_model_comparison.ipynb) | CatBoost and XGBoost extension; compares the final CatBoost model with HGB overall, by fold, and in the tail. | Liam Stapley | Ragib Nehal, Jonathan Deng (2026-11-10) | Complete (issue closed 2026-11-10) | Reviewed at `164653a`; last changed `0e3d96d` | [`independent_review.md`](../Gate%204/independent_review.md) |
| [`final_model_comparison_results/`](final_model_comparison_results/) | Final overall, stability, and tail comparison tables. | Liam Stapley | Ragib Nehal, Jonathan Deng | Complete | Reviewed at `164653a`; last changed `0e3d96d` | [`independent_review.md`](../Gate%204/independent_review.md) |
| [`model_comparison_summary.md`](controlled_model_comparison/model_comparison_summary.md) | Written summary of the comparison and the model choice. | Liam Stapley | Ragib Nehal, Jonathan Deng | Complete | `164653a` | [`controlled_model_comparison_report.md`](../../../../docs/team/october/Gate%203/controlled_model_comparison_report.md) |

### Final model and feature list (Issue #45 extension)

| Artifact | Purpose | Owner | Reviewer | Status | Commit / version | Review / decision record |
|---|---|---|---|---|---|---|
| [`final_top75_catboost_model.cbm`](../../../liam-stapley/model_experiment_outputs/final_top75_catboost_model.cbm) | The fitted final model, reused without retraining. | Liam Stapley | Ragib Nehal, Jonathan Deng | Complete; frozen for November | `164653a` | [`Gate 4/decision_record.md`](../Gate%204/decision_record.md) |
| [`final_catboost_features.csv`](../../../liam-stapley/model_experiment_outputs/final_catboost_features.csv) | The 75 predictors the final model needs. | Liam Stapley | Ragib Nehal, Jonathan Deng | Complete; frozen for November | `164653a` | [`Gate 4/decision_record.md`](../Gate%204/decision_record.md) |
| [`model_experiment_outputs/`](../../../liam-stapley/model_experiment_outputs/) | Feature ranking, feature-selection CV (130 vs top-75/50/30), CV results, summary, tail diagnostics, and validation predictions for the final model. | Liam Stapley | Ragib Nehal, Jonathan Deng | Complete | `164653a` | [`controlled_model_comparison_report.md`](../../../../docs/team/october/Gate%203/controlled_model_comparison_report.md) |
| [`final_model_pipeline.ipynb`](final_model_pipeline.ipynb) | Loads the frozen inputs, features, and saved model, and reproduces validation predictions without retraining. | Liam Stapley | Ragib Nehal, Jonathan Deng | Complete; validation MAE 1,136.34 reproduced | Reviewed at `164653a`; last changed `9e1a76c` | [`independent_review.md`](../Gate%204/independent_review.md) |
| [`final_model_pipeline_results/`](final_model_pipeline_results/) | Reproduced validation predictions and the pipeline receipt. | Liam Stapley | Ragib Nehal, Jonathan Deng | Complete | `9e1a76c` | [`independent_review.md`](../Gate%204/independent_review.md) |

### Feature experiments (Issue #46)

| Artifact | Purpose | Owner | Reviewer | Status | Commit / version | Review / decision record |
|---|---|---|---|---|---|---|
| [`feature-experiments-review/`](../../../ragib-nehal/oct-notebooks/feature-experiments-review/) | E02 reproduction, O1 near-constant field experiment, feature decisions, error diagnostics, largest errors, receipt, manifest, and verifier. | Ragib Nehal | Liam Stapley (approved PR #56, 2026-11-08) | Complete (issue closed 2026-11-08) | Run `OCT-RN-FEATURE-REVIEW-001`; code `b22c13b`; merged `48e3ed8`; last changed `a4f4d1b` (path fix in `analysis/error_analysis.ipynb`, after review) | [`feature_experiments_report.md`](../../../../docs/team/october/Gate%203/feature_experiments_report.md) |

## Notes

- The final model and feature list stay in `notebooks/liam-stapley/model_experiment_outputs/`, where `final_model_pipeline.ipynb` and the November evaluation load them. Moving them would break those paths.
- Liam Stapley's Issue #46 review says results were written to `review_checklist.md` and `gate3_approval_record.md` in the feature-experiments folder, but those updates were never committed. The PR #56 approval is the recorded review.
- Jonathan Deng's review commits (`9e1a76c`, `0e3d96d`) reran `final_model_pipeline.ipynb` and `final_model_comparison.ipynb` and added CatBoost to `requirements.txt`. The rerun outputs change line endings and file paths only; the MAE values match the reviewed commit `164653a`.
