# Review Checklist

**Issue:** #57

**Reviewer:** Ella Zou

**Artifact version / commit:** branch `rn-issue-57` as merged by PR #67
(initial package `a494ecb`; review fix `c1e9763` from PR #69)

## Review

- [x] I reviewed the issue requirements and final artifacts.
- [x] I ran the relevant notebook from a fresh kernel.
- [x] The source and configuration match the documented methodology.
- [x] The calculated outputs are reproducible.
- [x] The results support the claims made in the report.
- [x] Anomalies and limitations are documented.
- [x] The issue checklist accurately reflects the completed work.

Issue #57 adds no new executable notebook; the relevant runs are the frozen
October pipeline and the Gate 2 evaluation that uses this plan. See
**Reviewer checks** below for what was rerun.

## Findings and resolution

Ella Zou raised two findings on PR #67 on 2026-11-17. Both are resolved.

| Finding | Resolution |
|---|---|
| The presentation outline said top 75 "retained comparable or slightly stronger performance." This overstated the ~250-iteration subset evidence and mixed it with the final 500-iteration CV result. | Fixed in PR #69 (`c1e9763`), merged into `rn-issue-57` on 2026-11-18. The row now reports the subset CV MAEs (130: 1,160.00; 75: 1,159.79; 50: 1,161.12; 30: 1,167.15) separately from the final CV MAE of 1,153.58 ± 7.19. |
| The Gate 2 output names and contents in PR #68 differed from the plan's "Planned Gate 2 Outputs" section. | The team kept the plan unchanged and regenerated the Gate 2 outputs to match it (`2eb51fc`, `6504eed` on PR #68). The model, features, constants, thresholds, metric code, and test MAEs did not change. |

## Author checks before merge

Recorded by Ragib Nehal on 2026-11-30. These checks are not the reviewer's.

- All seven SHA-256 hashes in `frozen_final_evaluation_plan.md` match the
  files on the branch.
- Every repository path referenced by the Gate 1 documents exists, except the
  planned Gate 2 outputs, which Issue #58 creates.
- `git diff --check` passes.

## Reviewer checks

Run by Ella Zou on 2026-11-30 against `main` at `5599099`, in an isolated
Python 3.9.6 environment with CatBoost 1.2.10, pandas 2.3.3, and NumPy 2.0.2.

- **Fresh run.** No new notebook exists for #57, so I reran the saved model's
  inference with a fresh interpreter instead of rerunning the October notebook:
  - **Validation:** I loaded `final_top75_catboost_model.cbm` and predicted the
    28,248 validation claims. MAE is `1136.341877632517`, identical to the frozen
    October value (difference 0.0).
  - **Test:** the Gate 2 verification script also passed 36/36 against the
    evaluation that follows this plan (see
    `notebooks/final-deliverables/November/Gate 2/independent_review.md`).
- **Source and configuration.**
  - All seven SHA-256 hashes in `frozen_final_evaluation_plan.md` match the
    files on `main`.
  - The saved model has MAE loss, depth 8, learning rate 0.08, 500 trees, and
    seed 42.
  - It uses the 75 listed features in saved order, 61 of them categorical.
  - The manifest gives 131,822 / 28,248 / 28,248 claims.
- **Calculated values.**
  - The training-mean constant (`3038.8402548133095`), the training-median
    constant (`2115.39`), and the p90/p99 thresholds (`6401.738` /
    `14024.143299999967`) recompute exactly from the training partition.
  - The CV and validation reference MAEs match `final_catboost_summary.csv` and
    `October/Gate 2/baseline_results.csv`.
- **Freeze before test scoring.**
  - The plan was first committed on 2026-11-16 at 01:23 (`a494ecb`). The
    protected test was first scored on 2026-11-16 at 21:24 (`ffdcb78`). The only
    later edit to the plan (`3de2246`) changed header line breaks.
  - The model and feature list were last changed on 2026-11-08 (`164653a`).
  - The only pre-scoring code that references test IDs is a guard asserting
    that they are absent from validation predictions.
- **Outline.** The subset CV MAEs in `presentation_outline.md` match
  `catboost_feature_selection_cv.csv`.
- **Issue checklist.** All seven boxes on Issue #57 are checked, and each
  matches the evidence above.

## Review result

**Status:** Approved by Ella Zou on 2026-11-30. Both findings are resolved, and
the reviewer checks above found no discrepancy. PR #67 was merged before this
approval so that Gate 2 and Gate 3 work could continue.

**Disagreements or limitations:**
- **Timing.** The handoff report says Issue #58 would run the frozen plan
  "after November Gate 1 review and approval." In practice, the protected test
  was scored on 2026-11-16, with Challenge Advisor approval, before this
  approval was recorded. The plan, model, and features were frozen before
  scoring, and no post-test change was made, so this is a process deviation, not
  a result defect. The November Gate 2 report also discloses it.
- **Carried-forward limitations.** The limitations in
  `docs/team/november/Gate 1/october_handoff_and_november_plan_report.md` still
  apply to final-evaluation and presentation claims.

**Date:** 2026-11-30 (findings raised 2026-11-17)
