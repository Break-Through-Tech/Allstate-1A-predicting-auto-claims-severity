# October Gate 2 Artifact Bundle

**Gate purpose:** Set the constant baselines every model must beat, and build preprocessing that learns only from training rows.

**Gate status:** Complete. Issue #43 closed on 2026-10-21 and Issue #44 on 2026-10-27, both with a recorded review. [`gate2_approval_record.md`](leakage-safe-model-inputs/gate2_approval_record.md) records Gate 2 as approved.

**Bundle checked at commit:** `cd892a6` (branch `ragib/issue-63`)

Owner, reviewer, and status values come from the issue reports in [`docs/team/october/Gate 2/`](../../../../docs/team/october/Gate%202/). "Commit" is the last commit that changed the file; the run receipts record the commit each run used.

## Artifacts

### Constant baselines (Issue #43)

| Artifact | Purpose | Owner | Reviewer | Status | Commit / version | Review / decision record |
|---|---|---|---|---|---|---|
| [`constant_baselines.ipynb`](constant_baselines.ipynb) | Fits training-mean and training-median constants and scores them on validation. | Ella Zou | Liam Stapley (recomputed with `notebooks/liam-stapley/verify_baselines.py`) | Complete (issue closed 2026-10-21) | `785a8df` | [`reproducible_baselines_report.md`](../../../../docs/team/october/Gate%202/reproducible_baselines_report.md) |
| [`baseline_results.csv`](baseline_results.csv) | Validation MAE of the two constants (mean 1,962.92; median 1,805.09). | Ella Zou | Liam Stapley | Complete | `1812832` | [`reproducible_baselines_report.md`](../../../../docs/team/october/Gate%202/reproducible_baselines_report.md) |
| [`baseline_predictions.csv`](baseline_predictions.csv), [`baseline_checks.csv`](baseline_checks.csv) | Row-level validation predictions and the baseline checks. | Ella Zou | Liam Stapley | Complete | `785a8df` / `1812832` | [`reproducible_baselines_report.md`](../../../../docs/team/october/Gate%202/reproducible_baselines_report.md) |
| [`baseline_run_receipt.json`](baseline_run_receipt.json) | Source and manifest hashes, code hash, commit, and library versions for the run. | Ella Zou | Liam Stapley | Complete | Run commit `1812832` (working tree dirty); file `785a8df` | Itself |
| [`tests/test_october_baseline_artifacts.py`](../../../../tests/test_october_baseline_artifacts.py) | Automated checks of the baseline artifacts. | Ella Zou | Liam Stapley | Passing | `785a8df` | [`reproducible_baselines_report.md`](../../../../docs/team/october/Gate%202/reproducible_baselines_report.md) |

### Leakage-safe model inputs (Issue #44)

All files are in [`leakage-safe-model-inputs/`](leakage-safe-model-inputs/) and were last changed in `9e1cc8c`.

| Artifact | Purpose | Owner | Reviewer | Status | Commit / version | Review / decision record |
|---|---|---|---|---|---|---|
| [`preprocessing_pipeline.py`](leakage-safe-model-inputs/preprocessing_pipeline.py) | Reusable Ridge and gradient-boosting preprocessing, fit on training rows only. | Mia Chavez, Ragib Nehal | Mia Chavez (2026-10-27) | Complete (issue closed 2026-10-27) | `9e1cc8c` | [`leakage-safe-model-inputs.md`](../../../../docs/team/october/Gate%202/leakage-safe-model-inputs.md); [`gate2_approval_record.md`](leakage-safe-model-inputs/gate2_approval_record.md) |
| [`leakage_safe_model_inputs.ipynb`](leakage-safe-model-inputs/leakage_safe_model_inputs.ipynb) | Runs the pipeline, writes the evidence below, and reproduces the baselines. | Mia Chavez, Ragib Nehal | Mia Chavez | Complete | `9e1cc8c` | Same as above |
| [`feature_schema.json`](leakage-safe-model-inputs/feature_schema.json), [`categorical_vocabulary.json`](leakage-safe-model-inputs/categorical_vocabulary.json), [`category_handling_summary.csv`](leakage-safe-model-inputs/category_handling_summary.csv) | Aligned feature schema, training-only category vocabulary, and how rare and unseen levels were handled. | Mia Chavez, Ragib Nehal | Mia Chavez | Complete | `9e1cc8c` | Same as above |
| [`preprocessing_checks.csv`](leakage-safe-model-inputs/preprocessing_checks.csv), [`preprocessing_validation.md`](leakage-safe-model-inputs/preprocessing_validation.md), [`verify_preprocessing.py`](leakage-safe-model-inputs/verify_preprocessing.py) | Leakage and alignment checks, their write-up, and the independent verifier. | Mia Chavez, Ragib Nehal | Mia Chavez | Complete | `9e1cc8c` | Same as above |
| [`preprocessing_run_receipt.json`](leakage-safe-model-inputs/preprocessing_run_receipt.json) | Source, manifest, and code hashes, commit, and library versions for the run. | Mia Chavez, Ragib Nehal | Mia Chavez | Complete | Run commit `e819b36` (clean tree) | Itself |
| [`gate2_approval_record.md`](leakage-safe-model-inputs/gate2_approval_record.md) | Gate 2 review and decision. | Mia Chavez, Ragib Nehal | Not applicable (record) | Gate 2 approved | `9e1cc8c` | Itself |
| [`tests/test_leakage_safe_model_inputs.py`](../../../../tests/test_leakage_safe_model_inputs.py) | Automated checks of the preprocessing artifacts. | Mia Chavez, Ragib Nehal | Mia Chavez | Passing | `9e1cc8c` | Same as above |

## Notes

- The Issue #44 reviewer, Mia Chavez, is also a co-owner. No reviewer outside the owners was recorded.
- The baseline run receipt records a dirty working tree at `1812832`; `preprocessing_run_receipt.json` reproduces the same baseline MAEs from a clean tree.
- Local `__pycache__/` folders in `leakage-safe-model-inputs/` are not tracked and are not part of the bundle.
