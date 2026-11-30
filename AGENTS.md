# Repository Guidelines

## Project Structure & Module Organization

`data/allstate_claims_data.csv` is the supplied dataset; keep outputs separate from it. Reviewed milestone work goes under `notebooks/final-deliverables/<Month>/Gate N/` (for example, `notebooks/final-deliverables/October/Gate 3/`); each member's exploratory notebooks are in `notebooks/<name>/`. `docs/coach/` contains event notes and milestones. See `Challenge-Project-Overview.md` for the problem definition and `README.md` for results. There is no application source tree. `tests/` holds `unittest` checks on committed artifacts.

## Development Commands

For local Jupyter, work from the repository root:

```sh
python3.14 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m pip install jupyterlab
python -m jupyter lab notebooks
```

Use Python 3.14; `requirements.txt` pins scikit-learn and catboost to the versions used for the final results, and scikit-learn 1.6.1 does not install on Python 3.15. Add any other package your notebook imports. `ydata-profiling` is kept in `requirements-profiling.txt` because it does not install on Python 3.14. There is no build command. Run notebooks from top to bottom before sharing them.

## Google Colab and Drive Paths

For Colab only, upload or copy the repository (including `data/`) into your Google Drive, then run this cell before reading the CSV:

```python
from google.colab import drive
drive.mount("/content/drive")
```

Authorize access when prompted. Drive files then appear under `/content/drive/MyDrive/`. Set the path to **your** folder layout; the example notebook uses `MyDrive/Allstate 1A/Colab Allstate_1A/data/allstate_claims_data.csv`, which may differ on your Drive:

```python
from pathlib import Path
import pandas as pd
csv_path = Path("/content/drive/MyDrive/<your-folder>/data/allstate_claims_data.csv")
df = pd.read_csv(csv_path)
```

Replace `<your-folder>` and check `csv_path.exists()` before loading. Do not copy another contributor's personal Drive path unchanged.

## Coding Style & Naming Conventions

Use four spaces for Python indentation, `snake_case` for variables and notebook filenames, and descriptive Markdown headings. Explain each analysis near its code. Name notebooks by milestone and task, such as `notebooks/October/task_2_baseline.ipynb`. Keep generated reports, checkpoints, virtual environments, and derived datasets out of commits. No formatter or linter is configured; use PEP 8 style.

## Issue Reports & Reviews

Use the canonical templates in `docs/team/templates/` when creating or updating issue documentation. Start issue reports from `artifact_bundle_template.md` and independent reviews from `review_checklist.md`; preserve their core sections, replace all placeholders, use repository-relative artifact paths, and keep completion and review statuses accurate. Do not mark an issue or independent review complete until the required checks and reviewer approval are recorded.

## Testing Guidelines

Run `python -m unittest discover -s tests` from the repository root. No coverage threshold is configured. For notebook changes, restart the kernel and run all cells; check outputs against the narrative. For models, report mean absolute error (MAE) on held-out data, fit preprocessing only on training data, and document the split and random seed. Add tests under `tests/` for reusable Python modules.

## Post-Implementation Cleanup

Before declaring implementation complete, inspect `git status` and every file created or modified during the task.

- Remove temporary notes, debug output, scratch files, obsolete drafts, and superseded generated files created during the current task.
- Convert completed implementation plans into concise implementation records. Remove agent instructions, future-tense steps, and stale unchecked boxes while preserving decisions, delivered artifacts, verification results, limitations, and review status.
- Update references whose paths, commands, or artifact names changed.
- Do not delete pre-existing or user-authored files without explicit approval.
- Preserve approval records, reproducibility evidence, decision records, and other durable audit artifacts.
- Run `git diff --check` and inspect `git status --short` after cleanup.
- Leave the working tree clean before handoff, or explicitly report any remaining changes.

## Commit & Pull Request Guidelines

Recent commits use short subjects such as `task 1 notebook` and `docs: update next session date`; use an imperative summary and optional area prefix (`docs:`, `notebooks:`). In pull requests, describe the milestone, changes, dependency needs, and checks. Link the task or issue; include plots or screenshots when visual results change. Avoid committing personal paths or credentials.
