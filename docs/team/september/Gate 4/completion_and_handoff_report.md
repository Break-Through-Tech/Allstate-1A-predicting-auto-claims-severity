# Issues #13 and #22: September Completion, Independent Review, and October Handoff

**Status:** Closed on 2026-10-17; two of six handoff approvals recorded

**Owner(s):** Liam Stapley (completion record and handoff)

**Reviewer:** See the independent-review register below

**Artifact version:** Workflow Run `G3-20260929T042604Z-5ece32b7`, commit `5ece32b`

This report was written during Issue #61 (2026-11-30). The September Gate 4 records already lived in `notebooks/final-deliverables/September/Gate 4/`, but there was no report for them in `docs/team/`. This report links those records, lists the recorded approvals, and tracks what happened to each item the handoff deferred to October. It does not change the records themselves.

## Scope

- **Issue #13:** assemble the September Artifact Bundle and record the completion and independent-review status.
- **Issue #22:** write the October handoff and recommendation register, and get them approved by the full team.

## Final artifacts

| Artifact | Location | Purpose |
|---|---|---|
| Artifact Bundle checklist | [`artifact_bundle_checklist.md`](../../../../notebooks/final-deliverables/September/Gate%204/artifact_bundle_checklist.md) | Contents of the frozen September bundle. |
| Completion record | [`completion_review_record.md`](../../../../notebooks/final-deliverables/September/Gate%204/completion_review_record.md) | Frozen version IDs, review status, and the Gate 4 approval checklist. |
| Handoff review record | [`handoff_review_record.md`](../../../../notebooks/final-deliverables/September/Gate%204/handoff_review_record.md) | Team approvals, unresolved risks, and work deferred to October. |
| October modeling handoff | [`october_modeling_handoff.md`](../../../../notebooks/final-deliverables/September/Gate%204/october_modeling_handoff.md) | Frozen source, target, metric, split proposal, and modeling boundaries. |
| Recommendation register | [`october_recommendation_register.csv`](../../../../notebooks/final-deliverables/September/Gate%204/october_recommendation_register.csv) | Recommendations OCT-001 to OCT-009. |
| September report | [`september_report.md`](../../../../notebooks/final-deliverables/September/Gate%204/september_report.md) | Plain-language summary of September findings. |
| Retrospective | [`retrospective.md`](../../../../notebooks/final-deliverables/September/Gate%204/retrospective.md) | Team retrospective. |

## Method

Approvals were taken from the comments on Issues #13 and #22, from `handoff_review_record.md`, and from the September review registers. Each deferred item was checked against the October issues and reports that handled it.

## Results

### Recorded approvals

- **Handoff (Issue #22):** `handoff_review_record.md` marks Liam Stapley and Ragib Nehal as approved. Ragib Nehal posted the approval statement on [2026-10-06](https://github.com/Break-Through-Tech/Allstate-1A-predicting-auto-claims-severity/issues/22#issuecomment-6025856423). No approval is recorded for Mia Chavez, Ella Zou, Jonathan Deng, or Junaid Pathan.
- **Independent reviews:** [`independent_review_register.csv`](../../../../notebooks/final-deliverables/September/Gate%202/independent_review_register.csv) records approved reviews for all eight September artifacts (#10, #11, #15, #16, #17, #18, #19, #21). The three final reassigned reviews in `completion_review_record.md` (Mia Chavez for #17, Junaid Pathan for #15, Jonathan Deng for the Gate 3 sign-off) were not recorded.
- **Gate 3 sign-off:** [`gate3_signoff.csv`](../../../../notebooks/final-deliverables/September/Gate%203/reproducibility-and-october-readiness/gate3_signoff.csv) still shows `team_approval` as `pending`.

### Items deferred to October

| Deferred item | Outcome | Where it was handled |
|---|---|---|
| 80/20 train/validation split with seed 42, or an approved change before fitting | Changed before fitting. The approved design is 131,822 train / 28,248 validation / 28,248 protected test claims, with five CV folds inside train and seed 42. | Issue #41, [split design report](../../october/Gate%201/split_design_report.md) (PR #49) |
| Mean and median constant baselines | Done | OCT-005 |
| Categorical encoding and rare/unseen-level experiments | Partly done | OCT-001 |
| Linear and nonlinear model comparisons | Done | OCT-003, OCT-004 |
| Model fitting and hyperparameter tuning | Done | Issue #45 |
| Feature selection | Done | OCT-002, OCT-007 |
| Tail (severity-stratified) error analysis | Done | OCT-006 |
| Model interpretability | Done statistically. CatBoost model, permutation, and SHAP importance were combined into one ranking; the predictors stay anonymous. | Issue #45 extension; OCT-008 |
| Business-facing recommendations | In progress | November presentation (Issues #59 and #60) |
| Future-period or external stability check | Still deferred; no such data was available | OCT-009 |
| Challenge Advisor questions 1 to 3 | No direct answers recorded | The advisor guidance in the [October decision record](../../october/Gate%201/october_decision_record.md) covers feature engineering, correlated predictors, fair comparison, and input availability, but not these three questions. |

The OCT outcomes and their evidence are in the [October decision record](../../october/Gate%201/october_decision_record.md).

## Anomalies and limitations

- Issues #13 and #22 closed on 2026-10-17 without the six handoff approvals that Issue #22 required, without the three final reassigned reviews, and with the Gate 3 team sign-off still pending. The four unchecked boxes under "Final Gate 4 approval" in `completion_review_record.md` reflect this. This report records the gap; it does not add approvals after the fact.
- The reproducibility run used VS Code and local Jupyter instead of Google Colab. The handoff records this deviation, and the approval statement used on Issue #22 accepts it.

## Verification

- [x] Every deferred item is linked to the October work that handled it or marked as still deferred.
- [ ] All six members approved the handoff.
- [ ] The three final reassigned reviews were recorded.

**Reviewed by:** Pending

**Review date:** Pending

**Review notes:** Pending

## Completion

The issues are closed. This report is a retrospective record; the missing approvals listed above stay as recorded gaps.
