# IBM SkillsBuild — Credit Risk Dataset

This repository currently contains a CSV dataset named `german_credit_data_biased_training.csv`.

## Dataset overview

The file contains tabular records describing credit-related attributes, including:

- Checking account status and credit history
- Loan duration, purpose and amount
- Savings and employment duration
- Installment percentage and existing credit count
- Housing, property and telephone information
- Age, job category and dependants
- A target label named `Risk` (values shown include `Risk` and `No Risk`)

## File

- `german_credit_data_biased_training.csv` — dataset for exploratory data analysis and supervised-learning practice.

## Suggested learning workflow

1. Load the CSV with Python (for example, using pandas).
2. Inspect column names, data types, missing values and duplicate rows.
3. Explore class balance and distributions.
4. Review categorical and numerical features.
5. If building a model, split the data before fitting preprocessing steps and evaluate it with suitable metrics.

## Important note

The filename explicitly identifies this as a **biased training** dataset. Treat it as an educational data-science resource only. Do not use it to make real lending, eligibility or other consequential decisions. Investigate the dataset's source, documentation, limitations and potential bias before drawing conclusions.

## Project status

This repository currently stores the dataset; it does not yet include a completed analysis notebook or trained model. Any future analysis should document its methods, assumptions and evaluation results.
