# Issue #61: Final Project Documentation

**Status:** In progress

**Owner(s):** Ragib Nehal

**Reviewer:** Junaid Pathan (review pending)

**Artifact version:** branch `ragib/issue-61`; final commit pending

## Scope

Issue #61 updates the repository documentation so that it describes the final state of the project rather than the state at the end of an earlier milestone. That means:
- issue reports and handoffs
- project and folder README files
- reproduction instructions
- references to provisional models, open gates, and incomplete reviews

Issue #61 does not cover building the final-deliverables index or the artifact bundles (Issues #62 and #63), or removing superseded files (Issue #64). Where those issues need the same audit results, this report links to them.

## Work plan

### 1. Documentation structure (done on this branch)

- November issue reports go in `docs/team/november/Gate N/`, the same layout as September and October.
- `Allstate-Nov-Milestones.md` moved to `docs/coach/november-execution/`, next to the September milestone guide.
- `docs/team/documentation_guide.md` now covers every month and names the location of each kind of artifact.
- Report files were created for Issues #58–#64 (see Final artifacts).

### 2. Merge-dependent moves (after the open November PRs merge)

- PR #67 (Gate 1) adds `docs/team/november/Gate 1/october_handoff_and_november_plan_report.md`. It already follows the layout, so no change is needed.
- PR #66 adds `docs/team/november-execution/Gate 3/presentation_content.md`. Move it to `docs/team/november/Gate 3/presentation_content.md` and remove the empty `november-execution` folder. Do this on the PR #66 branch before it merges, or in a follow-up commit afterwards.
- After PR #68 merges, update `docs/team/november/Gate 2/final_evaluation_report.md` so it references the merged commit instead of branch `jonathan`.
- After PR #66 merges:
  - mark experiment E01 (Ridge) as run in `October/Gate 1/experiment_register.csv`;
  - record Ragib Nehal's 2026-11-16 approval on Issue #48 in the team-review table of `november_handoff.md`.
- After PRs #67 and #68 merge and Gate 2 is approved:
  - in `README.md` and `notebooks/final-deliverables/README.md`, remove the "awaiting review" notes and turn the November file names into links;
  - in the five October notes from step 5, change "pending review" to the approval.

### 3. Issue-report status audit (done on this branch)

Every September and October issue except #47 and #48 is closed, but 13 reports still showed a pending status, reviewer, or commit. For each one, the approval evidence was looked up in the issue comments, the PR reviews, and the gate review files (the September Gate 2 registers, `gate3_signoff.csv`, the October approval records, and `October/Gate 4/independent_review.md`). Each report now has a "Status audit (Issue #61, 2026-11-30)" section that links the evidence. A status was changed to approved only where an approval is recorded. Otherwise the report says what is missing.

| Report | Audited status | Evidence |
|---|---|---|
| `september/Gate 1/task_1_report.md` (#7) | Closed without a recorded review | Coach feedback; PR #23 approval predates the report; Gate 1 outputs reproduced in the frozen run reviewed under #14 |
| `september/Gate 1/task_2_report.md` (#8) | Closed without a recorded review | PR #24 approval predates the revision; outputs reproduced in the frozen run |
| `september/Gate 2/categorical_analysis_report.md` (#16) | Approved (Liam Stapley, 2026-10-04) | `independent_review_register.csv`, `method_approvals.csv` |
| `september/Gate 2/findings_and_review_report.md` (#11) | Approved (Liam Stapley, 2026-10-04) | Both Gate 2 registers; all six methods approved |
| `september/Gate 2/target_analysis_report.md` (#10) | Approved (Liam Stapley, 2026-10-04) | Both Gate 2 registers |
| `september/Gate 3/reproducibility_and_october_readiness_report.md` (#14) | Independent review complete; no team sign-off recorded | Ragib Nehal's #14 review; `gate3_signoff.csv` still `pending` |
| `october/Gate 1/preprocessing_and_experiment_plan_report.md` (#42) | Independent review complete; no full-team approval recorded | Ragib Nehal's #42 review; `gate1_approval_record.md` |
| `october/Gate 1/september_handoff_and_modeling_contract_report.md` (#40) | One team approval recorded | Ragib Nehal's #40 approval |
| `october/Gate 1/split_design_report.md` (#41) | Approved (Liam Stapley, 2026-10-17) | PR #49 review; #41 closing comment |
| `october/Gate 1/split_design_decision.md` (#41) | Thresholds and stopping rule relabeled as approved | PR #49 review |
| `october/Gate 1/october_decision_record.md` (#40) | "TBD" owners replaced by the issue and PR that handled each item | PRs #52, #54, #55, #56 |
| `october/Gate 3/controlled_model_comparison_report.md` (#45) | Approved (original 2026-11-03; extension 2026-11-10) | Ragib Nehal's #45 review; `October/Gate 4/independent_review.md` |
| `october/Gate 3/feature_experiments_report.md` (#46) | Independent review approved (Liam Stapley); Gate 3 team approval not recorded | PR #56 review; the review files he mentions were not committed |

`controllled_model_comparison_report.md` was renamed to `controlled_model_comparison_report.md`. No other file linked to it.

### 4. Handoffs and decision records (done on this branch, except the #47/#48 decision)

- New reports [`docs/team/september/Gate 4/completion_and_handoff_report.md`](../../september/Gate%204/completion_and_handoff_report.md) (Issues #13, #22) and [`docs/team/october/Gate 4/completion_and_handoff_report.md`](../../october/Gate%204/completion_and_handoff_report.md) (Issues #47, #48). Each links the Gate 4 records, lists the recorded approvals, and gives the status and evidence of every item the handoff carried forward.
- `october_decision_record.md` now has an Outcomes table for OCT-001 to OCT-009.
- The two handoff files themselves were not edited. PR #66 changes the team-review table in `november_handoff.md` and the E02 row of the experiment register, so editing them here would conflict.
- `controlled_model_comparison_report.md` listed six artifacts under `October/Gste 3/`, the folder's name before commit `ddc116d` renamed it. The paths now read `October/Gate 3/`.
- Still open: Issues #47 and #48 lack approvals from Liam Stapley, Mia Chavez, and Junaid Pathan, and #47 also lacks approval comments from Ragib Nehal and Jonathan Deng. The team has to decide whether to collect them or close with the gap recorded.

### 5. Outdated conclusions (done on this branch, except the wording that waits on Gate 2)

- Five October reports now have a "November test result (Issue #61, 2026-11-30)" section. Each gives the test result, says what it confirms, and links the Issue #58 report:
  - `October/Gate 4/decision_record.md`
  - `October/Gate 4/october_model_development_report.md`
  - `october/Gate 3/controlled_model_comparison_report.md`
  - `october/Gate 3/feature_experiments_report.md`
  - `october/Gate 2/reproducible_baselines_report.md`

  The test result changes none of their conclusions. It confirms:
  - the CatBoost validation result
  - the frozen constants
  - the underprediction of the largest claims

  Two conclusions remain validation results, because only CatBoost and the two constants were scored on test:
  - the ranking of model families
  - the top-75 choice

  The original text was not rewritten. `november_handoff.md` was left alone because PR #66 edits it.
- "Provisional" in the October records describes the model as it stood in October, so it stays. Only current-state text should call the model final, and only after Gate 2 is approved:
  - the README (step 6)
  - the "Reproduce provisional candidate" heading in `reproducing_results.md` (step 7)
  - the "pending review" sentence in the five notes above
- Number check: these files agree on the test figures:
  - `presentation_content.md` (PR #66 at `c70dec9`)
  - `final_evaluation_summary.md` and the result CSVs (PR #68 at `6504eed`)
  - the Issue #58 report
  - the October Gate 4 report

  The agreed figures:
  - MAE: 1,141.57 (CatBoost), 1,963.45 (mean constant), 1,806.35 (median constant)
  - improvements: 41.86% and 36.80%
  - segment support: 25,424 / 2,559 / 265
  - segment MAE: 870.38 / 2,982.06 / 9,386.40
  - 259 of 265 highest-loss claims underpredicted

  The slides round to one decimal (41.9%, 36.8%). The derived slide figures were checked against the PR #68 CSVs and match:
  - mean actual vs predicted loss per segment
  - the 0.25-point change from the validation improvements
  - 11× the ordinary-claim error

  One figure could be confused with the test MAE: the 250-iteration top-75 validation MAE, 1,141.14. It appears only in the October feature-subset tables, and `presentation_content.md` already keeps the 250- and 500-iteration runs apart.

### 6. README files (done on this branch)

- `README.md` replaces the AI Studio template. It covers:
  - the problem and the final results (test, validation, and CV)
  - the data and the split
  - the method by milestone, with the model comparison table
  - limitations
  - the repository layout
  - setup
  - the team, with each member's assigned issues
  - acknowledgements

  Every figure was checked against the Issue #45 report, the September report, and the PR #68 outputs. The README says the test evaluation is awaiting review in PR #68; it links files that exist on `main` and names unmerged files without links.
- New folder READMEs explain what each folder holds and how it is organized:
  - `notebooks/final-deliverables/README.md` (with a "Where to start" table)
  - `docs/team/README.md`
  - `docs/coach/README.md`
- The README team table lists each member's assigned issues from GitHub. It does not describe individual contributions beyond that; the team should check it during review.
- The final-deliverables README stands in for the index until Issue #62 builds it. Once #62 does, link the index from `README.md`.
- No license is stated. The template asks for one with the Challenge Advisor's approval, and no choice is recorded.

### 7. Reproduction instructions (done on this branch)

- `ydata-profiling` was removed from `requirements.txt`. It does not install on Python 3.14, and its only user was an individual September notebook (`notebooks/ragib-nehal/sep-notebooks/ragib_nehal_task_1.ipynb`) that is not part of the final deliverables.
- The README and `AGENTS.md` setup now name Python 3.14. On Python 3.15 the install fails because scikit-learn 1.6.1 has no 3.15 wheel.
- `AGENTS.md` no longer says that `requirements.txt` is empty or that there is no test directory. It now gives the test command and the `final-deliverables` layout, and drops the reference to `notebooks/EDA-Design.md`, which does not exist.
- `reproducing_results.md` has Ella Zou's three suggestions from Issue #47: "does not use" instead of "does not access", the baseline notebook path, and the expected validation MAE of 1,136.34. It also has the setup commands and a record of this rerun.
- The #46 error-analysis notebook now reads from `October/Gate 3/` instead of `October/Gste 3/`. Its committed outputs were left as reviewed.
- `tests/test_issue_21_artifacts.py` pointed to `ragib_nehal_task_13.ipynb` at its pre-move path, which caused one failure and one error. Two September reports had the same stale path, one as a broken link. All three now use `sep-notebooks/`. The #21 run manifest, the #46 record, and the notebook's own path constant were not changed: the first two are audit records, and changing the notebook would change the hash approved in the manifest.

**Clean-clone rerun (2026-11-30).** A fresh clone from GitHub was used, with a new Python 3.14.7 environment installed from the updated `requirements.txt` (numpy 2.5.5, pandas 3.1.1, scikit-learn 1.6.1, catboost 1.2.10). Each notebook ran from a fresh kernel, executed by `nbclient`:

| Notebook | Commit | Result |
|---|---|---|
| `October/Gate 2/constant_baselines.ipynb` | `main` `4c50ff4` | Validation MAE 1,962.92 and 1,805.09. Outputs match within 5e-13; only the last digit differs. |
| `October/Gate 3/final_model_pipeline.ipynb` | `main` `4c50ff4` | Validation MAE 1,136.34. Predictions byte-identical; only the receipt's environment versions changed. |
| `November/Gate 2/final_evaluation.ipynb` | PR #68 `6504eed` | Test MAE 1,141.57; all 53 checks passed. All outputs byte-identical; only the receipt's commit, run time, and versions changed. |
| #46 `error_analysis.ipynb` (path fixed) | `main` `4c50ff4` | CV and validation MAE identical. Predictions and diagnostics within 1.8e-12; fit times differ. |
| `python -m unittest discover -s tests` | `main` `4c50ff4` | 78 tests. 1 failure and 1 error before the #21 path fix; all pass after it. |

On this machine, a user-level `python3` Jupyter kernel shadowed the venv's kernel and could not import numpy. The README now tells readers to use the `.venv` kernel. No November reproduction guide was added; Issue #62 can decide whether it needs one after PR #68 merges.

### 8. Final check (done on this branch, except the independent review)

- **Link check:** every relative link in the 73 tracked Markdown files resolves (119 links). Two September reports linked to `ragib_nehal_task_9.ipynb` and `ragib_nehal_task_10.ipynb` at their paths before the move to `sep-notebooks/`; both are fixed.
- **Path check:** repository paths written as code spans were also checked. Three were stale and are fixed:
  - the September continuous-analysis notebook, which moved from `notebooks/liam-stapley/` to `September/Gate 2/`
  - the October final model comparison notebook, which is in `Gate 3/controlled_model_comparison/`
  - the notebook-naming example in `AGENTS.md`

  The remaining missing paths are expected. They are November files that were on PRs #66, #67, and #68 at the time of the check (step 2; all three merged on 2026-11-30), outputs planned by Issues #62 and #63, or records of paths that have since moved.
- **Whitespace:** `git -c core.whitespace=cr-at-eol diff --check origin/main...HEAD` passes. Without `cr-at-eol`, it reports only the line endings of existing CRLF files.
- **Other checks:** all 78 tests pass, and the branch diff contains no personal paths or credentials.
- **Independent review:** assigned to Junaid Pathan; pending. The result will be recorded below.

## Final artifacts

| Artifact | Location | Purpose |
|---|---|---|
| Documentation guide | `docs/team/documentation_guide.md` | Where each kind of document goes, for every month. |
| November milestone guide | `docs/coach/november-execution/Allstate-Nov-Milestones.md` | Moved from `docs/team/november-execution/`. |
| Issue #58 report | `docs/team/november/Gate 2/final_evaluation_report.md` | Gate 2 final evaluation report. |
| Issue #59 report | `docs/team/november/Gate 3/presentation_development_report.md` | Gate 3 presentation report (outline). |
| Issue #60 report | `docs/team/november/Gate 4/final_presentation_and_rehearsal_report.md` | Final presentation and rehearsal (outline). |
| Issue #61 report | `docs/team/november/Gate 4/final_project_documentation_report.md` | This report. |
| Issue #62 report | `docs/team/november/Gate 4/canonical_final_deliverables_report.md` | Canonical final deliverables (outline). |
| Issue #63 report | `docs/team/november/Gate 4/artifact_bundle_organization_report.md` | Artifact bundle organization (outline). |
| Issue #64 report | `docs/team/november/Gate 4/repository_cleanup_and_final_review_report.md` | Repository cleanup and final review (outline). |
| September Gate 4 report | `docs/team/september/Gate 4/completion_and_handoff_report.md` | Approvals and deferred-item outcomes for Issues #13 and #22. |
| October Gate 4 report | `docs/team/october/Gate 4/completion_and_handoff_report.md` | Approvals and carried-forward items for Issues #47 and #48. |
| Project README | `README.md` | Problem, results, data, method, limitations, setup, and team. |
| Folder READMEs | `notebooks/final-deliverables/README.md`, `docs/team/README.md`, `docs/coach/README.md` | What each folder holds and where to start. |

## Method

The audit is based on:
- the `**Status:**` and reviewer fields of every report in `docs/team/`
- searches for "pending", "TBD", "provisional", and "not yet"
- the state of the issues for each milestone on GitHub

A status is changed only when approval evidence is found and linked.

## Results

- Step 3: 13 September and October reports were audited. Five now show a recorded approval, one decision record and one split decision were corrected, and six record which approval is missing (see the step 3 table).
- Step 4: every item that the September and October handoffs carried forward is now marked done, in progress, deferred, or open, with its evidence. All nine OCT recommendations have a recorded outcome. Two of them were only partly carried out: OCT-001 implemented one rare-level rule without comparing alternatives, and OCT-004 tested regularization but not correlated-pair reduction. OCT-009 stays deferred.
- Step 5: five October reports note the test result. It confirms their conclusions, and none were overturned. The test figures agree across PR #66, PR #68, and the November and October reports.
- Step 6: the project README now describes the final project instead of the template, and three folder READMEs explain the layout.
- Step 7: the baselines, the October pipeline, the November evaluation, and the #46 error analysis all reproduced from a clean clone in Python 3.14. The requirements now install on 3.14, and all 78 tests pass.
- Step 8: all 119 relative links in 73 Markdown files resolve after five stale paths were fixed. The whitespace check and the tests pass.

## Anomalies and limitations

- Several September and October gates closed without the full-team approvals their issues required (#7, #8, #13, #14, #22, #40, #42, #46). The audit records this; it does not add approvals after the fact.
- Issues #47 and #48 are open without six approvals each (see the October Gate 4 report).
- The rerun used newer numpy and pandas than the recorded runs, because `requirements.txt` pins only scikit-learn and catboost. Results matched, but a later release could differ.
- The November Gate 2 and Gate 3 reports depended on PRs #66, #67, and #68. All three merged on 2026-11-30, so the step 2 path and commit updates can now be made.

## Verification

- [x] Every September, October, and November report has an accurate status, reviewer, and commit, or a recorded reason.
- [x] Handoff items are completed, deferred, or recorded as open.
- [x] The README files describe the final workflow.
- [x] Reproduction instructions were followed from a clean clone.
- [x] The link check passes.
- [ ] Independent review completed.

**Reviewed by:** Pending (assigned to Junaid Pathan)

**Review date:** Pending

**Review notes:** Pending

## Completion

Not complete. Steps 1 and 3–8 are done, except the team decision on Issues #47 and #48, the wording that waits on Gate 2 approval, and the independent review. Step 2 was waiting for PRs #67, #68, and #66; all three merged on 2026-11-30, so it can proceed.
