# November Gate 2 Independent Review

## Reviewer

**Reviewer:** Ella Zou (not the evaluation author)

**Review date:** 2026-11-17

**Evaluation author:** Jonathan Deng

**Reviewed commit:** `ffdcb781f5cb076cc7369646920a63cd9dd390e7` (branch `jonathan`, "final evaluation notebook")

**Review procedure:** the eight independent-review steps in `notebooks/final-deliverables/November/Gate 1/frozen_final_evaluation_plan.md` (branch `rn-issue-57`)

**Verification script:** `notebooks/final-deliverables/November/Gate 2/verification/reproduce_final_test_evaluation.py`

**Environment:** isolated Python 3.9.6 virtual environment with CatBoost 1.2.10, pandas 2.3.3, and NumPy 2.0.2. The author's environment was Python 3.14.4, pandas 3.0.6, and NumPy 2.5.3; CatBoost matched exactly.

## Checks

The verification script ran 25 automated checks; all passed.

- [x] **1. Frozen hashes and partition counts.** The SHA-256 hashes of the source data, split manifest, saved `.cbm` model, 75-feature list, and tail-threshold file all match the frozen plan. Partitions are 131,822 train, 28,248 validation, and 28,248 test, and the manifest joins one-to-one on `id` (188,318 rows).
- [x] **2. Overall MAE recomputed.** Recomputed from `final_test_predictions.csv`: `1141.571999`. This matches the receipt and `final_test_model_comparison.csv`.
- [x] **3. Constant baselines on the same IDs.** The training constants reproduce: mean `3038.8403` and median `2115.39`. Their test MAEs reproduce: `1963.447313` (mean) and `1806.345236` (median).
- [x] **4. Segment membership, support, and MAE.** All segment labels match the frozen training thresholds (p90 `6401.738`, p99 `14024.1433`).

  | Segment | Claims | MAE |
  |---|---:|---:|
  | Below p90 | 25,424 | 870.38 |
  | p90 to p99 | 2,559 | 2,982.06 |
  | p99 and above | 265 | 9,386.40 |

- [x] **5. Model and feature configuration.**
  - The model loads from the saved `.cbm` file: MAE loss, depth 8, learning rate 0.08, 500 trees, seed 42.
  - The model's feature order matches the 75-feature list; 61 of the features are categorical.
- [x] **6. No post-test model changes.**
  - The model and feature-list files were last changed in commit `164653a` (2026-11-08), before test scoring.
  - The evaluation notebook contains no `fit`, cross-validation, or feature-importance calls.
  - The reviewed branch adds only the five Gate 2 files.
- [x] **7. Fresh deterministic inference.**
  - A fresh prediction run from the saved model matches the saved predictions to a maximum absolute difference of `1.82e-12`.
  - All 28,248 predictions are finite and non-negative.
  - Saved predictions cover exactly the 28,248 test IDs, and the saved `loss` values match the source.
- [x] **8. Decision recorded** (below).

## Findings

**Metrics.** Every reported metric reproduces exactly:
- CatBoost test MAE: 1,141.57
- improvement over the training-mean constant: 41.86%
- improvement over the training-median constant: 36.80%

The test MAE falls between the October CV result (1,153.58 ± 7.19) and the October validation result (1,136.34).

**Artifact discrepancies.** These are not metric defects, but they are differences from the frozen plan's "Planned Gate 2 Outputs" that the team should resolve or accept before Gate 2 approval:

1. **Paths differ from the plan.**
   - The notebook is `final_test_evaluation.ipynb`, not the planned `final_evaluation.ipynb`.
   - The outputs are in `test_evaluation_outputs/`, not the planned `final_evaluation_results/`.
   - Two file names differ from the plan:
     - `final_test_model_comparison.csv` instead of `final_evaluation_summary.csv`
     - `final_test_evaluation_receipt.json` instead of `final_evaluation_receipt.json`
2. **Planned outputs are missing:** `largest_absolute_errors.csv`, `final_evaluation_checks.csv`, and `final_evaluation_summary.md`.
3. **`final_test_predictions.csv` is missing planned columns:** signed error, plus mean- and median-constant predictions and errors.
4. **`final_test_tail_diagnostics.csv` covers CatBoost only.** The plan asks for per-model segment MAE, including both constants.
5. **The receipt is incomplete.** It does not record the Git commit, working-tree status, UTC run time, or output-file hashes required by plan step 1.

These items can be fixed by extending the evaluation notebook's output step. That would not change the model, features, constants, thresholds, or metric code, so the frozen plan permits a deterministic rerun.

## Decision

- [x] Critical final metrics independently reproduced
- [x] Gate 2 approved
- [ ] Gate 2 blocked

**Notes:** The final metrics are verified with no metric, alignment, or reproducibility discrepancy. On 2026-11-17, approval was held until the artifact discrepancies above were resolved and the November Gate 1 frozen plan was approved (Issue #57). The discrepancies were resolved in `6504eed` and re-verified on 2026-11-30 (see **Reviewer re-verification** below). The frozen plan was merged to `main` in PR #67, and the evaluation followed it. Formal Gate 1 approval is tracked separately in Issue #57 and was not yet recorded when Gate 2 was approved. Gate 2 approved by Ella Zou on 2026-11-30.

## Follow-up (2026-11-30)

- The artifact discrepancies above were addressed on branch `jonathan` in commit `6504eed`. The notebook is now `final_evaluation.ipynb`, the outputs are in `final_evaluation_results/`, and all planned outputs and columns are present. Predictions and metrics match `ffdcb78` exactly.
- The verification script now reads the new file names. It also checks all seven frozen hashes, the signed-error convention, the per-row constant predictions, and the segment MAEs of both constants. As an author-side check (not the reviewer's re-verification), Ragib Nehal ran it against `6504eed` with Python 3.14.7, and all 36 checks passed (maximum prediction difference `1.82e-12`).
- This review and its verification script were moved from PR #66 into PR #68 so that they ship with the evaluation they review.
- **Done:** Ella Zou re-verified `6504eed` on 2026-11-30 and updated the decision above (see below).

## Reviewer re-verification (2026-11-30)

**Re-verified outputs:** `final_evaluation_results/` at `6504eed`. The output files at branch head `66de483` are byte-identical to `6504eed`.

**Script version:** the verification script at `66de483`, which has 36 checks. The original 25-check result from 2026-11-17 came from the earlier version of the script at `fa870ef` (PR #66). The current version reads the renamed outputs, so it no longer runs against `ffdcb78`.

**Environment:** isolated Python 3.9.6 virtual environment with CatBoost 1.2.10, pandas 2.3.3, and NumPy 2.0.2, installed from `requirements.txt`.

**Result:** all 36 checks passed.
- The seven frozen hashes match.
- Fresh predictions from the saved model match the saved predictions to a maximum absolute difference of `1.819e-12`.
- Test MAE is `1141.571999` (CatBoost), `1963.447313` (training-mean constant), and `1806.345236` (training-median constant), which is 41.86% and 36.80% lower than the constants.
- Segment counts (25,424 / 2,559 / 265) and the CatBoost and constant segment MAEs reproduce.

**Discrepancies resolved:** all five artifact discrepancies listed under **Findings** are fixed. The notebook and outputs use the planned names, all planned output files are present, the predictions file has the signed-error and constant columns, the tail diagnostics include both constants, and the receipt records the run identity and output hashes.

**Correction to the follow-up above:** predictions match `ffdcb78` exactly. The metrics match within the 1e-6 tolerance, not exactly; for example, the training-mean constant MAE is `1963.4473134991124` at `ffdcb78` and `1963.4473134991129` at `6504eed`.

**Non-blocking follow-ups** (these do not affect the reported metrics):
1. A failed run leaves no record. In `final_evaluation.ipynb`, `record_check` stops the run as soon as a required check fails, but the checks CSV and the receipt are only written at the end. A failure in the last step can also leave a new `final_test_predictions.csv` next to the old receipt, whose output hashes then no longer match. The frozen plan asks for a failed run to be preserved.
2. `docs/team/november/Gate 2/final_evaluation_report.md` ticked "Required outputs were generated and checked", including this review, before the decision above was recorded.
3. The verification script always exits with status 0, even when checks fail. It also stops with an error, instead of recording a FAIL, if the saved predictions have the wrong row count.
4. The script does not independently check the expanded segment statistics (such as the underprediction rate), `largest_absolute_errors.csv`, or the receipt's `output_sha256` values.
