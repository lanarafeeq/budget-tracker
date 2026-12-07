# budget-tracker
# Monthly Budget Tracker

**Course:** DBTE7556 Introduction to Python Programming (CA4 project)
**Student:** Lana Rafeeq

A small Python app for university students. Set a monthly budget in AED, add expenses by category, and see a summary that shows how much is left and warns when you are close to or over the limit. Budgets can be saved to a file and reopened later.

## Files

| File | What it is |
|---|---|
| `Phase1_requirements_sheet-Lana_Rafeeq.docx` | Phase 1: problem, features, algorithm |
| `Phase2_budget_tracker.ipynb` | Phase 2: class, console version and test log |
| `Lana_Phase3_gradio_app.ipynb` | Phase 3: Gradio app and file saving (final code) |
| `budgets.json` | Sample saved record |
| `Lana_Rafeeq_Final_Report.docx` | Final report |
| `requirements.txt` | Packages needed |

## Required packages

- Python 3
- gradio (the notebook installs it with `%pip install -q gradio`)

`json`, `math` and `os` come with Python.

## How to launch the app

1. Open `Lana_Phase3_gradio_app.ipynb` in Google Colab (or Jupyter).
2. Choose **Runtime > Run all**.
3. The Gradio screen appears under the last code cell. In Colab it also gives a temporary public link.

## How to add expenses

1. Type your name, month (e.g. `December 2026`) and monthly budget in AED.
2. Pick a category, type an amount and press **Add expense**.
3. The expense table and summary update on the right.

## How to save and open a saved record

1. Press **Save budget**. The record is written to `budgets.json`.
2. Restart the kernel and run all cells again.
3. Type the same name and month and press **Load budget**. The saved expenses and summary come back.

To try the sample record, put `budgets.json` in the same folder as the notebook (in Colab, upload it in the Files panel), then load **Lana** and **December 2026**.

## Status rules
1. Below 80% of the budget: On track
2. 80% to 100%: Close to limit
3. Over 100%: Over budget

- Below 80% of the budget: **On track**
- 80% to 100%: **Close to limit**
- Over 100%: **Over budget**
