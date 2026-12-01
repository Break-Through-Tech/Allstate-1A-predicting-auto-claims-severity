# September Gate 3 Artifact Bundle

**Gate purpose:** Produce the evidence behind each September finding, record the limitations, and rerun the whole September workflow from a committed revision.

**Gate status:** Issues #18, #19, and #21 have approved independent reviews. Ragib Nehal reviewed the Issue #14 reproducibility run on 2026-10-06. Issues #12 and #20 are complete (closed 2026-09-28); their second assignees are listed as reviewers, though neither posted a review, and the team sign-off in [`gate3_signoff.csv`](reproducibility-and-october-readiness/gate3_signoff.csv) is still `pending`.

**Bundle checked at commit:** `cd892a6` (branch `ragib/issue-63`)

Each evidence folder holds the outputs of one issue, so each folder gets one row. Owner, reviewer, and status values come from the issue reports in [`docs/team/september/Gate 3/`](../../../../docs/team/september/Gate%203/), the September review register, and GitHub issue assignees where no report exists. "Commit" is the last commit that changed the folder.

## Artifacts

### Evidence folders

| Artifact | Purpose | Owner | Reviewer | Status | Commit / version | Review / decision record |
|---|---|---|---|---|---|---|
| [`data_quality_evidence/`](data_quality_evidence/) | Reproduced source profile, 28 validation checks, numeric ranges, support and target-relationship tables, current anomaly register (Issue #18). Written by [`ragib_nehal_task_9.ipynb`](../../../ragib-nehal/sep-notebooks/ragib_nehal_task_9.ipynb). | Ragib Nehal | Liam Stapley | Approved 2026-09-27 | v1.0, `0b4d49b`; hashes in `run_manifest.json` | [`data_quality_evidence_report.md`](../../../../docs/team/september/Gate%203/data_quality_evidence_report.md); register row `#18` |
| [`target_distribution_evidence/`](target_distribution_evidence/) | Original-unit target statistics, high-loss share, and the three target views (Issue #19). Written by [`ragib_nehal_task_10.ipynb`](../../../ragib-nehal/sep-notebooks/ragib_nehal_task_10.ipynb). | Ragib Nehal | Liam Stapley | Approved 2026-10-04 | v1.0, `b5564fb` | [`target_distribution_report.md`](../../../../docs/team/september/Gate%203/target_distribution_report.md); register row `#19` |
| [`categorical-evidence/`](categorical-evidence/) | Low-support, dominant-level, high-cardinality, and uneven-target evidence for the categorical fields (Issue #20). | Liam Stapley | Ella Zou (second assignee; review not posted) | Complete (issue closed 2026-09-28) | `9425502` | [`categorical_evidence_report.md`](../../../../docs/team/september/Gate%203/categorical_evidence_report.md) |
| [`continuous-evidence/`](continuous-evidence/) | Continuous distribution inventory, field correlations, and `cont2` binned summary (Issue #12). | Mia Chavez | Junaid Pathan (second assignee; review not posted) | Complete (issue closed 2026-09-28) | `a13e56c` | No issue report; completion comment on Issue #12 |
| [`findings-and-limitations/`](findings-and-limitations/) | Evidence checks and independent recalculation for each finding in the v2.0.0 register (Issue #21). Written by [`ragib_nehal_task_13.ipynb`](../../../ragib-nehal/sep-notebooks/ragib_nehal_task_13.ipynb). | Ragib Nehal | Liam Stapley | Approved 2026-10-04 | `8858010` | [`findings_and_limitations_report.md`](../../../../docs/team/september/Gate%203/findings_and_limitations_report.md); register row `#21` |

### Reproducibility run

| Artifact | Purpose | Owner | Reviewer | Status | Commit / version | Review / decision record |
|---|---|---|---|---|---|---|
| [`reproducibility-and-october-readiness/`](reproducibility-and-october-readiness/) | Full rerun of the September notebooks, reproducibility checks, dependency versions, seed inventory, and the frozen October evaluation plan (Issue #14). | Ella Zou, Mia Chavez, Liam Stapley | Ragib Nehal | Complete (issue closed 2026-10-17); independent review 2026-10-06 | Run `G3-20260929T042604Z-5ece32b7` at `5ece32b`; last changed `ffe21ce` | [`reproducibility_and_october_readiness_report.md`](../../../../docs/team/september/Gate%203/reproducibility_and_october_readiness_report.md); [`gate3_signoff.csv`](reproducibility-and-october-readiness/gate3_signoff.csv) |

## Notes

- The canonical findings register is [`Gate 2/findings_register.csv`](../Gate%202/findings_register.csv) v2.0.0. The `findings-and-limitations/` folder holds only its evidence checks.
- Three source notebooks live in `notebooks/ragib-nehal/sep-notebooks/` rather than in this folder. They are linked, not copied.
- Issue #12 has no report in `docs/team/`; the closing comment on the GitHub issue is the only record.
- The Issue #20 report lists its artifacts under `Categorical-evidence/`; the folder on disk is `categorical-evidence/`.
- The reproducibility run used VS Code and local Jupyter instead of Google Colab. Ragib Nehal's Issue #22 approval accepts this deviation.
