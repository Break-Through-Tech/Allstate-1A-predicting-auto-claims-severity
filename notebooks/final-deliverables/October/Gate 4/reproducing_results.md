# Reproducing October Results

## Environment

Use the committed repository version and the dependency versions recorded in the final run receipts. Set up Python 3.14 as described in the [project README](../../../../README.md#setup):

```sh
python3.14 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

`requirements.txt` pins scikit-learn 1.6.1 and catboost 1.2.10. Run notebooks with the `.venv` kernel.

## Frozen inputs

- Modeling data: `OCT-MD-001`
- Split: `OCT-SPLIT-001`
- Seed: 42
- Train: 131,822
- Validation: 28,248
- Test: 28,248, reserved and unused

## Reproduce baselines

Run `notebooks/final-deliverables/October/Gate 2/constant_baselines.ipynb`. It produces:

- Mean baseline validation MAE: 1,962.92
- Median comparator validation MAE: 1,805.09

## Reproduce provisional candidate

Run:

`notebooks/final-deliverables/October/Gate 3/final_model_pipeline.ipynb`

This pipeline:

- verifies the frozen source and split;
- loads the saved top-75 feature list;
- loads the final CatBoost `.cbm` model;
- reproduces validation predictions;
- calculates validation MAE in original `loss` units;
- confirms finite predictions;
- does not use the protected test partition. It reads the full source file, then keeps only training and validation rows.

## Expected candidate configuration

- Model: `CatBoostRegressor`
- Features: 75
- Loss: MAE
- Depth: 8
- Learning rate: 0.08
- Maximum iterations: 500
- Seed: 42
- 5-fold CV MAE: 1,153.58
- CV SD: 7.19
- Validation MAE: 1,136.34

## Required checks

Confirm:

- 28,248 unique validation IDs;
- no overlap between training and validation IDs;
- no test IDs in predictions;
- predictions align one-to-one with validation rows;
- MAE is computed in original `loss` units;
- source and split hashes match the approved bundle.
## Reproduction record (Issue #61, 2026-11-30)

The pipeline was rerun from a fresh clone of `main` (commit `4c50ff4`) in a new Python 3.14.7 environment installed from `requirements.txt` (numpy 2.5.5, pandas 3.1.1, scikit-learn 1.6.1, catboost 1.2.10). Validation MAE was 1,136.34 (1,136.341877632517). `final_pipeline_validation_predictions.csv` was byte-identical to the committed file. Only the environment versions in the run receipt changed. The original run used Python 3.14.4, numpy 2.5.3, and pandas 3.0.6.

The baseline notebook was rerun in the same environment. Validation MAE was 1,962.92 for the mean baseline and 1,805.09 for the median comparator. Its predictions and results matched the committed files to within 5e-13; the only differences were in the last floating-point digit.

The applied suggestions are Ella Zou's from her Issue #47 approval: "does not use" instead of "does not access", the baseline notebook path, and the expected validation MAE.
