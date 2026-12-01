# November Gate 1 Artifact Bundle

**Gate purpose:** Confirm the October handoff, freeze the final-evaluation procedure before the protected test partition is opened, and set the initial presentation outline.

**Gate status:** Merged by PR #67 (`cd892a6`). Ella Zou approved the Gate 1 package on 2026-11-30 (`912a2f4`) after both of her findings were resolved. Issue #57 can close.

**Bundle checked at commit:** `912a2f4` (`main`)

Owner, reviewer, and status values come from [`october_handoff_and_november_plan_report.md`](../../../../docs/team/november/Gate%201/october_handoff_and_november_plan_report.md) and [`independent_review.md`](independent_review.md). "Commit" is the last commit that changed the file.

## Artifacts

### Handoff and frozen plan (Issue #57)

| Artifact | Purpose | Owner | Reviewer | Status | Commit / version | Review / decision record |
|---|---|---|---|---|---|---|
| [`october_handoff_and_november_plan_report.md`](../../../../docs/team/november/Gate%201/october_handoff_and_november_plan_report.md) | Maps each Issue #57 requirement to evidence; confirms the frozen CatBoost candidate and that the test partition is unused; carries forward October limitations. | Ragib Nehal, Liam Stapley | Ella Zou (approved 2026-11-30) | Merged; approved | `912a2f4`; merged `cd892a6` | [`independent_review.md`](independent_review.md) |
| [`frozen_final_evaluation_plan.md`](frozen_final_evaluation_plan.md) | Freezes the model, inputs and seven SHA-256 hashes, MAE metric, constant baselines, tail thresholds, outputs, and defect policy before test scoring. | Ragib Nehal, Liam Stapley | Ella Zou (approved 2026-11-30) | Frozen 2026-11-16; approved | `3de2246`, merged `cd892a6` | [`independent_review.md`](independent_review.md) |
| [`presentation_outline.md`](presentation_outline.md) | Initial presentation story, slide scope, and section owners. | Ragib Nehal, Liam Stapley | Ella Zou (approved 2026-11-30) | Merged; wording fix from review applied (PR #69, `c1e9763`); approved | `3de2246`, merged `cd892a6` | [`independent_review.md`](independent_review.md) |
| [`independent_review.md`](independent_review.md) | Reviewer checklist, the two findings and their resolutions, and author checks. | Ella Zou | Not applicable (review record) | Approved 2026-11-30 | `912a2f4` | Itself |

## Notes

- PR #67 was merged with the review open so Gate 2 and Gate 3 could continue. Ella Zou recorded approval on 2026-11-30. Her review notes that the protected test was scored on 2026-11-16, before that approval, after the plan, model, and features were frozen.
- The plan's own header still reads "Approval: Pending November Gate 1 review"; the frozen plan was not edited after approval.
- The plan is executed in November Gate 2 (Issue #58). Its "Planned Gate 2 Outputs" section is the reference for the Gate 2 output names.
