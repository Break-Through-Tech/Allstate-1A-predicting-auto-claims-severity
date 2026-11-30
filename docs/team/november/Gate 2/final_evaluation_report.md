# Issue #58: Final Evaluation and Diagnostics

**Status:** In progress

**Owner(s):** Jonathan Deng and Junaid Pathan

**Reviewer:** Ella Zou (re-verification of `6504eed` pending)

**Artifact version:** branch `jonathan`, commit `6504eed` (outputs) and `2eb51fc` (notebook code); not yet merged. First execution: `ffdcb78`.

## Scope

Issue #58 runs the frozen top-75 CatBoost model once on the protected test partition, following the frozen final-evaluation plan from Issue #57. It compares the model against the training-mean and training-median constants on the same test claims, reports error by loss segment, and compares test MAE with the October CV and validation results. No fitting, tuning, or feature change is allowed after the test results are seen.

## Final artifacts

All paths below are on branch `jonathan` until PR #68 merges.

| Artifact | Location | Purpose |
|---|---|---|
| Frozen final-evaluation plan | `notebooks/final-deliverables/November/Gate 1/frozen_final_evaluation_plan.md` | Defines the inputs, hashes, constants, thresholds, outputs, and defect policy (Issue #57, PR #67). |
| Evaluation notebook | `notebooks/final-deliverables/November/Gate 2/final_evaluation.ipynb` | Verifies the frozen inputs, scores the test partition, and writes every output. |
| Test predictions | `notebooks/final-deliverables/November/Gate 2/final_evaluation_results/final_test_predictions.csv` | Per-claim loss, CatBoost and constant predictions, signed and absolute errors, and loss segment. |
| Summary table | `notebooks/final-deliverables/November/Gate 2/final_evaluation_results/final_evaluation_summary.csv` | Test MAE for each model and CatBoost's improvement over each constant. |
| Tail diagnostics | `notebooks/final-deliverables/November/Gate 2/final_evaluation_results/final_tail_diagnostics.csv` | Segment support and MAE for all three models, plus extra CatBoost error statistics. |
| Largest errors | `notebooks/final-deliverables/November/Gate 2/final_evaluation_results/largest_absolute_errors.csv` | The 20 largest CatBoost absolute errors. |
| Check log | `notebooks/final-deliverables/November/Gate 2/final_evaluation_results/final_evaluation_checks.csv` | 53 recorded checks (49 required), each with expected and observed values. |
| Run receipt | `notebooks/final-deliverables/November/Gate 2/final_evaluation_results/final_evaluation_receipt.json` | Commit, clean-tree flag, run time, library versions, input hashes, metrics, and output hashes. |
| Results summary | `notebooks/final-deliverables/November/Gate 2/final_evaluation_results/final_evaluation_summary.md` | Plain-language summary written by the notebook, including the October comparison and reporting limits. |
| Independent review | `notebooks/final-deliverables/November/Gate 2/independent_review.md` | Ella Zou's reproduction of the critical metrics, moved into PR #68 from PR #66. |
| Verification script | `notebooks/final-deliverables/November/Gate 2/verification/reproduce_final_test_evaluation.py` | Independent reproduction script used by the review, moved into PR #68 from PR #66. |

## Method

- **Inputs:** the notebook checks all seven SHA-256 hashes in the frozen plan before it selects any test rows. These cover the source data, split manifest, saved `.cbm` model, feature list, October pipeline notebook, October baseline notebook, and tail-threshold file.
- **Partition:** the 28,248 `test` rows from the October split manifest (`OCT-SPLIT-001`), sorted by `id`.
- **Scoring:** the saved model is loaded and never refit. It uses the 75 features in their saved order, and the 61 categorical columns are cast with `astype(str)`.
- **Comparators:** the frozen training-mean (3,038.84) and training-median (2,115.39) constants, read from `notebooks/final-deliverables/October/Gate 2/baseline_results.csv`.
- **Segments:** frozen training thresholds p90 = 6,401.738 and p99 = 14,024.1433, read from `notebooks/final-deliverables/October/Gate 1/high_loss_support.csv`. The segments are `ordinary_loss` (below p90), `high_loss` (p90 up to p99), and `highest_loss` (p99 and above).
- **Signed error:** defined as prediction minus loss, so a negative value is an underprediction.

## Results

| Model | Test MAE | CatBoost improvement |
|---|---:|---:|
| Final top-75 CatBoost | 1,141.57 | — |
| Training-mean constant | 1,963.45 | 41.86% |
| Training-median constant | 1,806.35 | 36.80% |

| Segment | Claims | CatBoost MAE | Mean-constant MAE | CatBoost underprediction rate |
|---|---:|---:|---:|---:|
| Ordinary loss | 25,424 | 870.38 | 1,446.24 | 46.2% |
| High loss | 2,559 | 2,982.06 | 5,676.22 | 86.9% |
| Highest loss | 265 | 9,386.40 | 15,730.85 | 97.7% |

**October comparison:**
- Test MAE is 0.46% above October validation (1,136.34). The plan's flag threshold is 2%.
- It is 1.04% below the CV mean (1,153.58 ± 7.19) and inside the CV mean ± 2 SD range (1,139.20–1,167.96).
- Neither plan flag is raised.

**Other checks:** there are no negative predictions (the minimum is 235.07). All 49 required checks pass.

Source: `final_evaluation_summary.csv`, `final_tail_diagnostics.csv`, and `final_evaluation_receipt.json`.

## Anomalies and limitations

- The model underpredicts large claims systematically. In the highest-loss segment, the mean signed error is −9,321, and 259 of 265 claims are underpredicted.
- The highest-loss segment has only 265 claims, so its MAE is noisier than the overall MAE.
- The test result comes from one internal random split. It does not show performance on future periods or in production.
- The predictors are anonymous. Feature influence does not establish business meaning or causation.
- The first execution (`ffdcb78`) did not match the plan's output layout. The output step was rerun in `6504eed` without changing the model, features, constants, thresholds, or metrics. Predictions match `ffdcb78` exactly (maximum difference 0.0, same ID order).

## Verification

- [x] Final notebook runs from a fresh kernel. It was run twice on a clean tree, and every output except the receipt's run time was byte-identical.
- [x] Required outputs were generated and checked (all plan outputs, including `independent_review.md`, are in PR #68).
- [ ] Issue requirements have been completed (pending Gate 2 approval).
- [x] Calculated outputs match the recorded source and configuration (all 49 required checks pass).
- [ ] Independent review completed, if required. Ella Zou reproduced every metric at `ffdcb78` (25/25 checks). As an author-side check, the updated script passes 36/36 against `6504eed`; Ella has not yet re-verified it herself.

**Reviewed by:** Ella Zou (first execution); re-verification pending

**Review date:** 2026-11-17 (first execution)

**Review notes:** All metrics reproduced at `ffdcb78`. The review listed five differences from the plan's output layout, and `6504eed` addresses them. Approval is pending her re-verification and the Gate 1 approval (PR #67 is merged; approval is still pending).

## Completion

The issue is not complete. Outstanding:
- Record Gate 1 approval (PR #67 is merged).
- Get Jonathan's confirmation of the `6504eed` notebook changes.
- Get Ella's re-verification and recorded Gate 2 decision.
- Merge PR #68, then remove the duplicate Gate 2 review files from PR #66.
