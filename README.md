# Predicting Auto Claims Severity

Break Through Tech AI Studio, Fall 2026. Challenge project hosted by Allstate.

The final cost of an auto insurance claim can take months to settle, because repairs and legal decisions take time. This project predicts a claim's final paid amount (`loss`) from anonymized claim and vehicle fields. An estimate available when the claim is filed can help set reserves and show what drives high costs. Models are judged by mean absolute error (MAE) in the original `loss` units.

## Results

The final model is a CatBoost regressor that uses 75 of the 130 predictors. It was scored once on 28,248 protected test claims that were not used for training, tuning, or model selection.

| Model | Test MAE |
|---|---:|
| Final top-75 CatBoost | **1,141.57** |
| Training-mean constant (required baseline) | 1,963.45 |
| Training-median constant | 1,806.35 |

- CatBoost's test error is 41.86% lower than predicting the training mean for every claim, and 36.80% lower than predicting the training median.
- Test MAE is 0.46% above validation MAE (1,136.34) and within two standard deviations of the five-fold cross-validation mean (1,153.58 ± 7.19). The model held up on unseen claims.
- Error grows with claim size. Test MAE is 870.38 for claims below the training 90th percentile, 2,982.06 between the 90th and 99th percentiles, and 9,386.40 at or above the 99th percentile. The model underpredicts 259 of those 265 largest claims; on average it predicts about half of their actual loss.

The test evaluation is in pull request #68, which is awaiting review. Its report is [`docs/team/november/Gate 2/final_evaluation_report.md`](docs/team/november/Gate%202/final_evaluation_report.md).

## Data

`data/allstate_claims_data.csv`, supplied by Allstate and committed to this repository:
- 188,318 claims, one row each, with no missing cells or duplicate rows
- `id`, 116 categorical fields (`cat1`–`cat116`), 14 continuous fields scaled to 0–1 (`cont1`–`cont14`), and the target `loss`
- The predictors are anonymized, so the project can describe statistical associations but not what any field means or causes.
- `loss` is heavily right-skewed: median 2,115.57, mean 3,037.34, maximum 121,012.25.

The data was split once, at random with seed 42, before any model was fitted:

| Partition | Claims | Use |
|---|---:|---|
| Train | 131,822 | Fitting, with five fixed cross-validation folds |
| Validation | 28,248 | Comparing models and choosing the final one |
| Protected test | 28,248 | Final evaluation only, scored once in November |

## Method

The project ran in three monthly milestones, each split into four gates with independent review.

**September: data understanding.** The team checked the data's identity and quality, and profiled the target, the categorical fields (level counts and rare levels), and the continuous fields (distributions, correlations with `loss` and with each other). See the [September report](notebooks/final-deliverables/September/Gate%204/september_report.md).

**October: model development.** The team froze the split and the preprocessing rules, fitted constant baselines, and compared model families under the same folds:

| Model | Predictors | 5-fold CV MAE | Validation MAE |
|---|---:|---:|---:|
| Training-mean constant | 0 | 1,968.12 | 1,962.92 |
| Training-median constant | 0 | 1,810.48 | 1,805.09 |
| Linear regression | 130 | 1,310.31 | 1,290.13 |
| Ridge | 130 | 1,308.55 | 1,290.43 |
| Random forest | 130 | 1,243.54 | 1,223.51 |
| XGBoost | 130 | 1,183.31 | 1,162.00 |
| HistGradientBoosting | 130 | 1,172.29 | 1,151.17 |
| CatBoost | 130 | 1,160.00 | 1,142.33 |
| **CatBoost, final** | **75** | **1,153.58** | **1,136.34** |

Boosted trees beat the linear models by a wide margin. The 75 predictors were the top of a combined CatBoost, permutation, and SHAP importance ranking; they matched all 130 predictors on CV error. The final model uses MAE loss, depth 8, learning rate 0.08, up to 500 iterations, and seed 42, with CatBoost's native handling of the 61 categorical predictors it keeps. See the [October model development report](notebooks/final-deliverables/October/Gate%204/october_model_development_report.md).

**November: final evaluation and presentation.** The team froze the model, its inputs, and the evaluation procedure, then scored the protected test set once without refitting or changing features. The plan is in pull request #67.

## Limitations

- This is one internal held-out evaluation on one random split. It does not show how the model would perform on future claims, in production, or at first filing, and it does not set reserves for individual claims.
- The September analysis looked at the full dataset, including the claims later held out for testing, and the feature ranking used validation claims. No model was fitted, tuned, or selected on test claims.
- The largest claims are underpredicted, and the top 1% of test claims is only 265 claims, so their metrics are less stable.
- The predictors are anonymous, so the important predictors are statistical signals with no confirmed business meaning.

## Repository layout

| Path | Contents |
|---|---|
| [`notebooks/final-deliverables/`](notebooks/final-deliverables/README.md) | Final notebooks, generated results, and gate records, by month and gate. Start here. |
| [`docs/team/`](docs/team/README.md) | One report per issue, by month and gate, plus templates and the documentation guide. |
| [`docs/coach/`](docs/coach/README.md) | Milestone guides and session notes from the program. |
| `notebooks/<name>/` | Each member's working notebooks. Exploratory; the final versions are in `final-deliverables/`. |
| `tests/` | Checks on committed artifacts (split, baselines, preprocessing, review registers). |
| [`Challenge-Project-Overview.md`](Challenge-Project-Overview.md) | The challenge as set by Allstate. |

## Setup

Use Python 3.14. The final runs used Python 3.14 with scikit-learn 1.6.1 and catboost 1.2.10, which `requirements.txt` pins. scikit-learn 1.6.1 has no Python 3.15 wheel, so `pip install` fails on 3.15.

```sh
git clone https://github.com/Break-Through-Tech/Allstate-1A-predicting-auto-claims-severity.git
cd Allstate-1A-predicting-auto-claims-severity
python3.14 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m pip install jupyterlab
python -m jupyter lab notebooks
```

In Jupyter, use the kernel from `.venv`. If a notebook cannot import `numpy` or `catboost`, it is running in another environment.

To reproduce the October validation result, follow [`reproducing_results.md`](notebooks/final-deliverables/October/Gate%204/reproducing_results.md). The final model file is `notebooks/liam-stapley/model_experiment_outputs/final_top75_catboost_model.cbm`; the reproduction notebooks load it rather than retraining. The October pipeline and the November test evaluation (pull request #68) were rerun from a clean clone on 2026-11-30 with these steps, and both reproduced their recorded results.

`ydata-profiling` is in `requirements-profiling.txt`, not `requirements.txt`, because it does not install on Python 3.14. It is only used for one September data profile.

## Team

| Member | GitHub | Main areas (issue numbers) |
|---|---|---|
| Liam Stapley | [@liamstapley](https://github.com/liamstapley) | Data dictionary (#15), split design (#41), baselines (#43), CatBoost and XGBoost modeling (#45), October report and handoff (#47, #48) |
| Jonathan Deng | [@jonathandeng7](https://github.com/jonathandeng7) | Categorical and target evidence (#16, #19, #21), split design (#41), model comparison (#45), October review (#47), final evaluation (#58) |
| Ragib Nehal | [@ragib-nehal](https://github.com/ragib-nehal) | Continuous analysis and data quality (#17, #18, #19, #21), leakage-safe inputs (#44), feature experiments (#46), final evaluation plan (#57), documentation (#61) |
| Mia Chavez | [@MiaChavez1](https://github.com/MiaChavez1) | Analysis contract and target method (#9, #10), continuous evidence (#12), preprocessing plan (#42), leakage-safe inputs (#44), feature experiments (#46) |
| Junaid Pathan | [@junaid-pathan](https://github.com/junaid-pathan) | Target method and continuous evidence (#10, #12), data quality (#18), model comparison (#45), final evaluation (#58) |
| Ella Zou | [@ezixuan27](https://github.com/ezixuan27) | Categorical method and evidence (#16, #20), split design (#41), baselines (#43), presentation content (#59) |

All six members share the gate reviews, the presentation (#59, #60), and the final repository review (#64).

## Acknowledgements

Thanks to our Challenge Advisor, Nancy Zhang of Allstate, and to our Break Through Tech AI Studio coach.
