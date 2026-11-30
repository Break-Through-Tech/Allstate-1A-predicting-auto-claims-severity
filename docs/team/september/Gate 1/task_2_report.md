# Issue #8: Schema and Integrity

**Status:** Closed without a recorded review (issue closed 2026-09-28)

**Owner(s):** Gate 1 team

**Reviewer:** Not recorded

## Status audit (Issue #61, 2026-11-30)

Issue #8 was closed on 2026-09-28. The non-author verification requested on
[2026-09-24](https://github.com/Break-Through-Tech/Allstate-1A-predicting-auto-claims-severity/issues/8#issuecomment-5805328670) was not recorded, and the
fields below that say "Pending" were never completed. Related evidence:

- Liam Stapley approved [PR #24](https://github.com/Break-Through-Tech/Allstate-1A-predicting-auto-claims-severity/pull/24) (Mia Chavez's schema and
  integrity work) on 2026-09-19, before the notebook and this report were
  revised in response to the coach's
  [2026-09-23 feedback](https://github.com/Break-Through-Tech/Allstate-1A-predicting-auto-claims-severity/issues/8#issuecomment-5797826551).
- The frozen September workflow run `G3-20260929T042604Z-5ece32b7` reproduced
  `profile.csv`, `validation_results.csv` and `anomaly_register.csv` byte for
  byte ([`reproducibility_checks.csv`](../../../../notebooks/final-deliverables/September/Gate%203/reproducibility-and-october-readiness/reproducibility_checks.csv)).
  Ragib Nehal independently reviewed that run on
  [2026-10-06](https://github.com/Break-Through-Tech/Allstate-1A-predicting-auto-claims-severity/issues/14#issuecomment-6010718801).

## Scope

Validate the source schema, identifier integrity, missingness, duplicate rows, continuous predictor ranges, regression target, and categorical representation.

## Final artifacts

| Artifact | Location |
|---|---|
| Validation notebook | `notebooks/final-deliverables/September/Gate 1/task_2.ipynb` |
| Source profile | `notebooks/final-deliverables/September/Gate 1/profile.csv` |
| Validation results | `notebooks/final-deliverables/September/Gate 1/validation_results.csv` |
| Anomaly register | `notebooks/final-deliverables/September/Gate 1/anomaly_register.csv` |

## Method

Task 2 validates the authoritative source before generating the column profile and validation evidence.

Categorical fields are treated as unordered labels. Continuous fields are checked for numeric values within the documented 0-to-1 range. The regression target is checked for numeric, finite, and strictly positive values.

Calculated outputs are generated programmatically. Failed validation prevents publication of a new profile or validation-results file.

## Results

The completed workflow must establish:

- 188,318 rows and 132 columns.
- Exact documented header and column-role counts.
- Zero missing IDs and 188,318 unique IDs.
- Zero exact duplicate rows and zero missing cells.
- All continuous predictor values within the documented 0-to-1 range.
- Numeric, finite, strictly positive `loss` values.
- All 116 categorical predictors represented as unordered labels.
- One profile entry for each of the 132 source fields.

**Observed validation results:** See `validation_results.csv`.

**Clean workflow run:** Pending confirmation.

## Anomalies and limitations

The official anomaly register records confirmed anomalies and their handling decisions.

Successful validation checks are recorded in `validation_results.csv`, not as resolved anomalies.

**Confirmed anomalies:** Pending review of the current register and workflow results.

## Verification

- [ ] Clean workflow run completed.
- [ ] Source identity independently verified.
- [ ] Row, column, header, and role counts verified.
- [ ] Identifier uniqueness verified.
- [ ] Missingness and duplicate totals verified.
- [ ] Continuous ranges verified.
- [ ] Published artifacts checked for integrity.
- [ ] Anomalies and handling decisions reviewed.

**Reviewed by:** Pending

**Review date:** Pending

**Artifact version / commit:** Pending