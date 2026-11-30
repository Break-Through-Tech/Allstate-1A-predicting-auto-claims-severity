# October Gate 1 Artifact Bundle

**Gate purpose:** Turn the September handoff into a modeling contract, freeze the train/validation/test split, and fix the preprocessing and experiment plans before any model is fit.

**Gate status:** Complete. Issues #40 and #41 closed on 2026-10-17, and Issue #42 on 2026-11-08. Each has a recorded review or approval (below). The full-team approvals asked for in [`gate1_approval_record.md`](gate1_approval_record.md) and the #40 decision record were not all recorded.

**Bundle checked at commit:** `cd892a6` (branch `ragib/issue-63`); the `experiment_register.csv` row was updated for PR #66 (merged `9e0c933`)

Owner, reviewer, and status values come from the issue reports in [`docs/team/october/Gate 1/`](../../../../docs/team/october/Gate%201/). "Commit" is the last commit that changed the file.

## Artifacts

### Modeling contract and decisions (Issue #40)

| Artifact | Purpose | Owner | Reviewer | Status | Commit / version | Review / decision record |
|---|---|---|---|---|---|---|
| [`modeling_contract.md`](../../../../docs/team/october/Gate%201/modeling_contract.md) | Prediction task, frozen modeling data `OCT-MD-001`, eligible features, MAE metric, and boundaries. | Liam Stapley, Jonathan Deng | Ragib Nehal (approved 2026-10-13) | Complete (issue closed 2026-10-17) | `OCT-MD-001`; last changed `3bda669` | [`september_handoff_and_modeling_contract_report.md`](../../../../docs/team/october/Gate%201/september_handoff_and_modeling_contract_report.md) |
| [`october_decision_record.md`](../../../../docs/team/october/Gate%201/october_decision_record.md) | October decision on each September recommendation (OCT-001 to OCT-009), where it was handled, and its outcome. | Liam Stapley, Jonathan Deng | Ragib Nehal (approved 2026-10-13) | Complete (issue closed 2026-10-17); outcomes added by Issue #61 | `c86bf9d` | Itself |

### Split design (Issue #41)

| Artifact | Purpose | Owner | Reviewer | Status | Commit / version | Review / decision record |
|---|---|---|---|---|---|---|
| [`split_design_decision.md`](../../../../docs/team/october/Gate%201/split_design_decision.md) | 70/15/15 split, seed 42, 20 `loss` strata, and the rules for using each partition. | Ella Zou, Liam Stapley | Liam Stapley (approved PR #49, 2026-10-17) | Approved (`OCT-SPLIT-001`) | `OCT-SPLIT-001`; last changed `16a7dec` (status audit) | [`split_design_report.md`](../../../../docs/team/october/Gate%201/split_design_report.md) |
| [`split_design.ipynb`](split_design.ipynb) | Builds the partition manifest and every split check below. | Ella Zou, Liam Stapley | Liam Stapley | Approved 2026-10-17 | `14f0b54`; reviewed `31a93b8`, merged `a9c7ad4` | [`split_design_report.md`](../../../../docs/team/october/Gate%201/split_design_report.md) |
| [`partition_manifest.csv`](partition_manifest.csv) | `id`, `partition`, `cv_fold` for all 188,318 claims. Every later model uses it. | Ella Zou, Liam Stapley | Liam Stapley | Approved 2026-10-17 | SHA-256 `de10b0e1…a64b`, `3dbacbb` | [`split_design_report.md`](../../../../docs/team/october/Gate%201/split_design_report.md) |
| [`split_checks.csv`](split_checks.csv), [`partition_target_summary.csv`](partition_target_summary.csv), [`high_loss_support.csv`](high_loss_support.csv), [`categorical_level_coverage.csv`](categorical_level_coverage.csv) | Integrity and distribution checks, train vs validation target summary, high-loss support, unseen validation levels. | Ella Zou, Liam Stapley | Liam Stapley | Approved 2026-10-17 | `14f0b54` / `31a93b8` | [`split_design_report.md`](../../../../docs/team/october/Gate%201/split_design_report.md) |
| [`modeling_run_manifest.json`](modeling_run_manifest.json) | Frozen source, modeling-data, and split hashes. | Ella Zou, Liam Stapley | Liam Stapley | Approved 2026-10-17 | `3dbacbb` | [`split_design_report.md`](../../../../docs/team/october/Gate%201/split_design_report.md) |
| [`tests/test_october_split_artifacts.py`](../../../../tests/test_october_split_artifacts.py) | Automated checks of the split artifacts. | Ella Zou, Liam Stapley | Liam Stapley | Passing | `59e30c9` | [`split_design_report.md`](../../../../docs/team/october/Gate%201/split_design_report.md) |

### Preprocessing and experiment plans (Issue #42)

| Artifact | Purpose | Owner | Reviewer | Status | Commit / version | Review / decision record |
|---|---|---|---|---|---|---|
| [`preprocessing_plan.md`](preprocessing_plan.md) | Inputs, leakage boundaries, model-specific transformations, rare and unseen level handling. | Mia Chavez | Ragib Nehal (2026-10-27) | Complete (issue closed 2026-11-08) | `OCT-PLAN-001`, merged `0133815`; last changed `2c0a566` | [`preprocessing_and_experiment_plan_report.md`](../../../../docs/team/october/Gate%201/preprocessing_and_experiment_plan_report.md) |
| [`experiment_plan.md`](experiment_plan.md) | Baselines, candidate models, hypotheses, comparisons, and stopping rules. | Mia Chavez | Ragib Nehal (2026-10-27) | Complete (issue closed 2026-11-08) | `OCT-PLAN-001`, `2c0a566` | [`preprocessing_and_experiment_plan_report.md`](../../../../docs/team/october/Gate%201/preprocessing_and_experiment_plan_report.md) |
| [`experiment_register.csv`](experiment_register.csv) | Planned experiments. PR #66 marked E02 as `run` with its results; full results are recorded in the Gate 3 copy. | Mia Chavez | Ragib Nehal (2026-10-27) | Complete; superseded by the Gate 3 register for results | `fef4c48` (PR #66; previously `60ab631`) | [`preprocessing_and_experiment_plan_report.md`](../../../../docs/team/october/Gate%201/preprocessing_and_experiment_plan_report.md) |
| [`gate1_approval_record.md`](gate1_approval_record.md) | Frozen versions, artifact hashes, independent review, and team approval table for Gate 1. | Mia Chavez | Not applicable (record) | Ragib Nehal approved 2026-10-27; other approvals and the pass box not filled | `2c0a566` | Itself |

## Notes

- Liam Stapley both co-owns and approved the split design (PR #49). No reviewer outside the owners was recorded for Issue #41.
- The completed experiment register with results is [`Gate 3/controlled_model_comparison/model_comparison_results/experiment_register.csv`](../Gate%203/controlled_model_comparison/model_comparison_results/experiment_register.csv).
