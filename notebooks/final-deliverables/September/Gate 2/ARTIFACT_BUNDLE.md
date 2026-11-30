# September Gate 2 Artifact Bundle

**Gate purpose:** Fix the analysis contract, data dictionary, and analysis methods for the target, categorical, and continuous fields, and start the findings register.

**Gate status:** All six methods are approved in [`method_approvals.csv`](method_approvals.csv), and all Gate 2 artifacts have approved independent reviews in [`independent_review_register.csv`](independent_review_register.csv).

**Bundle checked at commit:** `cd892a6` (branch `ragib/issue-63`)

Owner, reviewer, and status values come from the issue reports in [`docs/team/september/Gate 2/`](../../../../docs/team/september/Gate%202/) and from the two registers. The registers identify each reviewed version by SHA-256; "Commit" is the last commit that changed the file.

## Artifacts

### Contract and data dictionary

| Artifact | Purpose | Owner | Reviewer | Status | Commit / version | Review / decision record |
|---|---|---|---|---|---|---|
| [`Plain_language_analysis_contract.md`](Plain_language_analysis_contract.md) | Objective, unit of analysis, target, metric, scope, and intended non-uses (Issue #9). | Mia Chavez | Liam Stapley | Complete (approved) | v1.0, `206cca5` | [`analysis_contract_report.md`](../../../../docs/team/september/Gate%202/analysis_contract_report.md) |
| [`data_dictionary.csv`](data_dictionary.csv) | 147 fields: 132 source fields and 15 derived fields (Issue #15). | Liam Stapley | Ragib Nehal | Approved 2026-09-24 | v1.1.0, SHA-256 `ff63a03a…fa32`, `894a4dc` | [`data_dictionary_report.md`](../../../../docs/team/september/Gate%202/data_dictionary_report.md); `method_approvals.csv` "Data dictionary" |

### Analysis notebooks and their outputs

| Artifact | Purpose | Owner | Reviewer | Status | Commit / version | Review / decision record |
|---|---|---|---|---|---|---|
| [`target_analysis.ipynb`](target_analysis.ipynb) | Target statistics and views on the original `loss` scale (Issue #10). | Mia Chavez, Junaid Pathan | Liam Stapley | Approved 2026-10-04 after requested changes | SHA-256 `18b2b4fc…d54f`, `dfeff52` | [`target_analysis_report.md`](../../../../docs/team/september/Gate%202/target_analysis_report.md); `method_approvals.csv` "Target views" |
| [`categorical_analysis_method.ipynb`](categorical_analysis_method.ipynb) | Levels, support, and target relationships for the 116 categorical fields; rare-level rule (Issue #16). | Ella Zou, Jonathan Deng | Liam Stapley | Approved 2026-10-04 | SHA-256 `98ac02eb…9289`, `6802218` | [`categorical_analysis_report.md`](../../../../docs/team/september/Gate%202/categorical_analysis_report.md); `method_approvals.csv` "Rare-level rule" |
| [`categorical_inventory.csv`](categorical_inventory.csv), [`categorical_level_target_tables.csv`](categorical_level_target_tables.csv) | Outputs of the categorical notebook, reused by Gate 3. | Ella Zou, Jonathan Deng | Liam Stapley (with the notebook) | Approved with the notebook | `441e78d` | [`categorical_analysis_report.md`](../../../../docs/team/september/Gate%202/categorical_analysis_report.md) |
| [`continuous_analysis.ipynb`](continuous_analysis.ipynb) | Distributions, quantile bins, and correlations for `cont1`–`cont14` (Issue #17). | Ragib Nehal | Liam Stapley | Approved 2026-09-23 | v1.0.0, SHA-256 `dfd2d8d9…1cc1`, `8cc4177` | [`continuous_analysis_report.md`](../../../../docs/team/september/Gate%202/continuous_analysis_report.md); `method_approvals.csv` "Continuous-bin rule", "Correlation methods" |
| [`continuous_analysis_evidence/`](continuous_analysis_evidence/) | Inventories, bin summaries, correlation tables, 29 figures, and manifest written by the continuous notebook. | Ragib Nehal | Liam Stapley (with the notebook) | Approved with the notebook | `441e78d`; hashes in `artifact_manifest.csv` | [`continuous_analysis_report.md`](../../../../docs/team/september/Gate%202/continuous_analysis_report.md) |

### Findings and review records

| Artifact | Purpose | Owner | Reviewer | Status | Commit / version | Review / decision record |
|---|---|---|---|---|---|---|
| [`findings_and_review.ipynb`](findings_and_review.ipynb) | First findings synthesis and review method (Issue #11). | Allstate 1A team (coordinator Liam Stapley) | Liam Stapley | Approved 2026-10-04; superseded by Issue #21 for current findings | `10d63c3` | [`findings_and_review_report.md`](../../../../docs/team/september/Gate%202/findings_and_review_report.md) |
| [`findings_register.csv`](findings_register.csv) | Canonical September findings register, expanded by Issue #21 at Gate 3. | Ragib Nehal (v2.0.0) | Liam Stapley | Approved 2026-10-04 | v2.0.0, SHA-256 `cd5b2944…3070`, `8858010` | [`findings_and_limitations_report.md`](../../../../docs/team/september/Gate%203/findings_and_limitations_report.md); `independent_review_register.csv` rows `#11`, `#21` |
| [`independent_review_register.csv`](independent_review_register.csv) | Independent review of each September artifact, keyed by SHA-256. | Allstate 1A team | Not applicable (record) | Current | `8858010` | Itself |
| [`method_approvals.csv`](method_approvals.csv) | Team approval of the six September methods. | Allstate 1A team | Not applicable (record) | All six approved | `8858010` | Itself |

## Notes

- Several reports leave "Artifact commit: Pending". The registers identify the reviewed versions by SHA-256 instead; see each report's status audit.
- Liam Stapley coordinated `findings_and_review.ipynb` (Issue #11) and is also its recorded reviewer, so its review was not independent of the owners.
- The Issue #11 report is superseded for current findings. Use the Issue #21 report and the v2.0.0 register.
