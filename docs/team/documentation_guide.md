# Team Documentation Guide

## Where work goes

| Content | Location |
|---|---|
| Individual working notebooks | `notebooks/<your-name>/` |
| Final notebooks, generated outputs, and gate-level records (handoffs, decision records, independent reviews) | `notebooks/final-deliverables/<Month>/Gate N/` |
| Issue reports | `docs/team/<month>/Gate N/` |
| Milestone guides from the coach | `docs/coach/<month>-execution/` |

`<Month>` is `September`, `October`, or `November` in `notebooks/final-deliverables/`. `<month>` is lowercase in `docs/team/` and `docs/coach/`. Each issue has one report in `docs/team/<month>/Gate N/`. The report links to its artifacts instead of copying them. When an independent review is saved as its own file next to the artifacts, the report links to it and summarizes the decision.

## Before marking an issue Done

1. Complete the work described in the issue.
2. Run the final notebook from a fresh kernel and check the outputs.
3. Complete the issue checklist. Leave unfinished requirements unchecked.
4. Add a short artifact report using the shared template in `docs/team/templates/`.
5. Link the final notebook, generated evidence, and report in an issue comment.
6. Record any anomalies, limitations, and handling decisions.
7. Have another teammate review the work when independent verification is required.
8. Record the reviewer's name and any unresolved feedback.

Do not close an issue until its required checks and documentation are complete.

## Updating final artifacts

Generate calculated values directly from the documented source and configuration. Do not manually edit calculated outputs.

Make changes on your branch and submit a PR for review. If an artifact changes after approval, rerun the relevant checks and update its documentation.

## Issue comments

Every completed issue should have a comment explaining what was done, where the final artifacts are located, the main results, and who reviewed them.

The report contains the detailed evidence. The issue comment can remain short.
