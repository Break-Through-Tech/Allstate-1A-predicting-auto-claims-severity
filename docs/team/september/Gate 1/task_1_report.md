# Issue #7: Source Identity and Access

**Status:** Closed without a recorded review (issue closed 2026-09-28)

**Owner(s):** Gate 1 team

**Reviewer:** Not recorded

## Status audit (Issue #61, 2026-11-30)

Issue #7 was closed on 2026-09-28. No independent review of this report was
recorded, and no teammate posted the access and fresh-kernel confirmations
requested on [2026-09-24](https://github.com/Break-Through-Tech/Allstate-1A-predicting-auto-claims-severity/issues/7#issuecomment-5805293263). The fields
below that say "Pending" were never completed. Related evidence:

- The coach (`ejparnell`) reviewed `task_1.ipynb` and its outputs on
  [2026-09-23](https://github.com/Break-Through-Tech/Allstate-1A-predicting-auto-claims-severity/issues/7#issuecomment-5797438068) and asked for issue
  documentation, which this report provides.
- Liam Stapley approved [PR #23](https://github.com/Break-Through-Tech/Allstate-1A-predicting-auto-claims-severity/pull/23) (Ragib Nehal's source-identity
  work) on 2026-09-19, before this report was written.
- The frozen September workflow run `G3-20260929T042604Z-5ece32b7` recorded the
  source SHA-256 `74037cb2…ae03` and reproduced the Gate 1 outputs byte for byte
  ([`reproducibility_checks.csv`](../../../../notebooks/final-deliverables/September/Gate%203/reproducibility-and-october-readiness/reproducibility_checks.csv)).
  Ragib Nehal independently reviewed that run on
  [2026-10-06](https://github.com/Break-Through-Tech/Allstate-1A-predicting-auto-claims-severity/issues/14#issuecomment-6010718801).

## Scope

Confirm the authoritative source dataset and access to the shared project materials.

## Final artifacts

| Artifact | Location |
|---|---|
| Source identity notebook | `notebooks/final-deliverables/September/Gate 1/task_1.ipynb` |
| Authoritative source | `data/allstate_claims_data.csv` |

## Method

The notebook checks the source file size, row count, column count, and exact header order. It calculates and displays the source SHA-256 hash.

The team separately confirms access to the working notebooks, shared project materials, and approved artifacts.

## Expected source identity

| Check | Expected |
|---|---|
| File size | 70,025,339 bytes |
| Data rows | 188,318 |
| Columns | 132 |
| Header | `id`, `cat1`–`cat116`, `cont1`–`cont14`, `loss` |
| SHA-256 | 74037cb248a1064e4d578692a4f4e5d8492ed1b2033daf643496e1b68b14ae03 |

## Results

**Notebook run:** Pending confirmation

**Observed SHA-256:** Pending

**Independent source verification:** Pending

**Access verification:** Pending

## Anomalies and limitations

Record any source identity mismatches in the shared anomaly register.

No source mismatch should be marked resolved without verifying the authoritative source.

## Verification

- [ ] Source identity checks passed.
- [ ] Source hash independently verified.
- [ ] All fellows have access.
- [ ] Coach has access.
- [ ] Challenge Advisor has access.
- [ ] Shared project materials are accessible.

**Reviewed by:** Pending

**Review date:** Pending