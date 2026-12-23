# Module 02 — Investigating Numerical Distributions

## Purpose
Move beyond identifying columns and inspect how numerical variables behave. The goal is to describe distributions, quantify spread, visualize shape, flag unusual observations, and make defensible engineering decisions.

## Learning outcomes
By the end, you should be able to:
- distinguish a variable's centre, spread, shape, and tails;
- choose and interpret mean/median and standard deviation/IQR appropriately;
- read histograms and boxplots without treating them as automatic truth;
- explain skewness and the effect of extreme observations;
- identify potential outliers and investigate them without automatically deleting them;
- write a concise, evidence-based distribution assessment.

## Dataset
`data/student_numeric_profiles.csv` contains 500 synthetic student observations. It is artificial practice data, not real student records. `student_id` is an identifier, not a measurement. Numerical variables:
- `study_hours`
- `attendance_pct`
- `previous_score`
- `commute_minutes`

Some values were deliberately made unusual to create investigation opportunities. Their presence does not mean they are errors.

## Recommended sequence
1. Read `notes/distribution-investigation.md`.
2. Work through `notebooks/02_numerical_distributions.ipynb` in order.
3. Complete `notes/module-exercises.md` using evidence from your notebook.
4. Record conclusions and engineering decisions, not just printed statistics.
5. Review the completion criteria below.

## Module boundary
This module investigates numerical distributions and potential unusual observations. Do not perform imputation, scaling, encoding, feature selection, outlier deletion, or model training yet. Those decisions belong in later modules and must be supported by investigation.

## Completion criteria
- You can explain what centre, spread, shape, and tails tell you.
- You can justify mean versus median and standard deviation versus IQR.
- You can interpret histogram and boxplot evidence together.
- You can explain why an IQR-rule flag is not proof of bad data.
- Your notebook contains written interpretations for at least three numerical columns.
- Your exercise answers cite observed evidence from this dataset.

## Repository placement
Place this folder at the repository root as `02-numerical-distributions/`.
