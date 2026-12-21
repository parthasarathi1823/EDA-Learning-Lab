# Module 01 — Understanding and Interrogating Data

## Purpose

Before plotting, cleaning, or training a machine-learning model, an engineer must understand what the dataset represents, how it is structured, and whether its contents are suitable for the intended problem.

This module develops the habit of interrogating data before making assumptions.

## Learning outcomes

By the end of this module, you should be able to:

1. Explain datasets, observations, variables, features, and target variables.
2. Distinguish identifiers and metadata from predictive features.
3. Load a CSV file into a pandas DataFrame.
4. Inspect dimensions, column names, data types, sample records, and summary information.
5. Identify initial data-quality questions without prematurely modifying the data.
6. Explain what each inspection result tells you and what it cannot tell you.

## Folder structure

```text
01-data-understanding/
├── README.md
├── GIT_WORKFLOW.md
├── data/
│   └── student_performance.csv
├── notebooks/
│   └── 01_dataset_understanding.ipynb
└── notes/
    ├── dataset-fundamentals.md
    ├── pandas-inspection.md
    └── module-exercises.md
```

## Dataset

`data/student_performance.csv` is a small **synthetic teaching dataset**. It is invented for practice and is not evidence about real students.

Each row represents one student record. The columns include an identifier, study and attendance information, a previous score, and a final score.

Do not assume that a column is useful just because it is numeric. In particular, investigate `student_id` before deciding whether it belongs in a model.

## Recommended study sequence

1. Read `notes/dataset-fundamentals.md`.
2. Read `notes/pandas-inspection.md`.
3. Run `notebooks/01_dataset_understanding.ipynb` from top to bottom.
4. Complete `notes/module-exercises.md` without copying answers from the notebook.
5. Review the Git workflow in `GIT_WORKFLOW.md` and complete the Pull Request.

## Completion criteria

You have completed this module when you can:

- Explain the meaning of every column in the dataset.
- State the unit of observation.
- Identify a plausible prediction target and candidate features.
- Interpret `shape`, `columns`, `dtypes`, `head`, `sample`, `info`, and `describe`.
- Identify at least three questions that require further investigation.
- Complete a feature-branch workflow and merge a Pull Request into `main`.

## Important boundary

This module is about **understanding and inspecting** data. Do not perform extensive cleaning, imputation, encoding, scaling, outlier removal, or model training yet. Those require separate reasoning and will be covered in later modules.
