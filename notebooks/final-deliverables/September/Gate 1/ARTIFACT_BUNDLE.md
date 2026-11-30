# September Gate 1 Artifact Bundle

**Gate purpose:** Confirm the authoritative source file and validate its schema and integrity.

**Gate status:** Complete. Issues #7 and #8 closed on 2026-09-28. Liam Stapley approved the pull requests behind both (#23, #24); no separate issue review was posted. The outputs were later reproduced byte for byte in the frozen September run `G3-20260929T042604Z-5ece32b7`, which Ragib Nehal reviewed on 2026-10-06.

**Bundle checked at commit:** `cd892a6` (branch `ragib/issue-63`)

Owner, reviewer, and status values come from the issue reports in [`docs/team/september/Gate 1/`](../../../../docs/team/september/Gate%201/). "Commit" is the last commit that changed the file.

## Artifacts

### Source

| Artifact | Purpose | Owner | Reviewer | Status | Commit / version | Review / decision record |
|---|---|---|---|---|---|---|
| [`data/allstate_claims_data.csv`](../../../../data/allstate_claims_data.csv) | Authoritative claims source used by every later gate. | Supplied by Allstate | Not applicable | Frozen | SHA-256 `74037cb2…ae03` | [`task_1_report.md`](../../../../docs/team/september/Gate%201/task_1_report.md) |

### Notebooks

| Artifact | Purpose | Owner | Reviewer | Status | Commit / version | Review / decision record |
|---|---|---|---|---|---|---|
| [`task_1.ipynb`](task_1.ipynb) | Source identity and access checks (Issue #7). | Gate 1 team (PR #23, Ragib Nehal) | Liam Stapley (approved PR #23, 2026-09-19) | Complete (issue closed 2026-09-28) | `e06941c` | [`task_1_report.md`](../../../../docs/team/september/Gate%201/task_1_report.md) |
| [`task_2.ipynb`](task_2.ipynb) | Schema, identifier, missingness, duplicate, range, and target checks (Issue #8). | Gate 1 team (PR #24, Mia Chavez) | Liam Stapley (approved PR #24, 2026-09-19) | Complete (issue closed 2026-09-28) | `b6fe61f` | [`task_2_report.md`](../../../../docs/team/september/Gate%201/task_2_report.md) |

### Generated evidence (written by `task_2.ipynb`)

| Artifact | Purpose | Owner | Reviewer | Status | Commit / version | Review / decision record |
|---|---|---|---|---|---|---|
| [`profile.csv`](profile.csv) | Field-level profile of all 132 source fields. | Gate 1 team (PR #24, Mia Chavez) | Liam Stapley (approved PR #24) | Complete; reproduced in run `G3-20260929T042604Z-5ece32b7` | `441e78d` | [`reproducibility_checks.csv`](../Gate%203/reproducibility-and-october-readiness/reproducibility_checks.csv) |
| [`validation_results.csv`](validation_results.csv) | Pass/fail results of the schema and integrity checks. | Gate 1 team (PR #24, Mia Chavez) | Liam Stapley (approved PR #24) | Complete; reproduced in run `G3-20260929T042604Z-5ece32b7` | `441e78d` | [`reproducibility_checks.csv`](../Gate%203/reproducibility-and-october-readiness/reproducibility_checks.csv) |
| [`anomaly_register.csv`](anomaly_register.csv) | First anomaly register, written at Gate 1. | Gate 1 team (PR #24, Mia Chavez) | Liam Stapley (approved PR #24) | Complete; reproduced; superseded for current use (see notes) | `441e78d` | [`reproducibility_checks.csv`](../Gate%203/reproducibility-and-october-readiness/reproducibility_checks.csv) |

## Notes

- Liam Stapley approved PR #23 before the Issue #7 report was written, and PR #24 before `task_2.ipynb` was revised for the coach's 2026-09-23 feedback. The byte-for-byte rerun in the frozen run, reviewed by Ragib Nehal on 2026-10-06, covers the revised versions. See the status audits in the two reports.
- The current anomaly register is [`Gate 3/data_quality_evidence/anomaly_register.csv`](../Gate%203/data_quality_evidence/anomaly_register.csv) (Issue #18, approved). The Gate 1 copy is kept because the frozen run checks it.
