# Final Deliverables

This folder holds the reviewed version of each milestone's work: final notebooks, the results they generate, and the gate records (approvals, independent reviews, decision records, and handoffs). Members' exploratory notebooks are in `notebooks/<name>/`. The issue report that explains each artifact is in [`docs/team/`](../../docs/team/README.md).

Folders follow `<Month>/Gate N/`. Generated outputs sit next to the notebook that writes them and should not be edited by hand.

## Where to start

| To see | Open |
|---|---|
| What the data looks like | [`September/Gate 4/september_report.md`](September/Gate%204/september_report.md) |
| How the model was built and chosen | [`October/Gate 4/october_model_development_report.md`](October/Gate%204/october_model_development_report.md) |
| How to rerun the October results | [`October/Gate 4/reproducing_results.md`](October/Gate%204/reproducing_results.md) |
| The final model pipeline (validation only) | [`October/Gate 3/final_model_pipeline.ipynb`](October/Gate%203/final_model_pipeline.ipynb) |
| The protected test evaluation | `November/Gate 2/final_evaluation.ipynb` (pull request #68, awaiting review) |

## September: data understanding

| Gate | Contents |
|---|---|
| Gate 1 | Source identity and schema checks (`task_1.ipynb`, `task_2.ipynb`). |
| Gate 2 | Analysis contract; target, categorical, and continuous analysis methods; findings and review registers. |
| Gate 3 | Evidence for target distribution, data quality, categorical and continuous fields, findings and limitations; full rerun of the September notebooks. |
| Gate 4 | Artifact bundle checklist, completion and handoff records, October modeling handoff, recommendations OCT-001 to OCT-009, September report, retrospective. |

## October: model development

| Gate | Contents |
|---|---|
| Gate 1 | Split design and partition manifest (`OCT-SPLIT-001`), preprocessing and experiment plans, experiment register, Gate 1 approval record. |
| Gate 2 | Constant baselines; leakage-safe preprocessing pipeline with its schema, vocabulary, and verifier. |
| Gate 3 | Controlled model comparison; final top-75 CatBoost pipeline. The saved model and its features are in `notebooks/liam-stapley/model_experiment_outputs/`. |
| Gate 4 | Independent review, model selection decision, October report, November handoff, reproduction instructions. |

## November: final evaluation and presentation

These folders arrive with open pull requests:

| Gate | Contents | Pull request |
|---|---|---|
| Gate 1 | Frozen final-evaluation plan and presentation outline. | #67 |
| Gate 2 | Final evaluation notebook and `final_evaluation_results/`: test predictions, summary, tail diagnostics, largest errors, checks, and run receipt. | #68 (independent review in #66) |
