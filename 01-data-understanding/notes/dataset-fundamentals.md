# Dataset Fundamentals

## 1. What is a dataset?

A dataset is an organized collection of observations and the information recorded about those observations. It is commonly represented as a table, although real-world datasets can also be text, images, audio, time series, graphs, or combinations of these.

For a tabular dataset:

- A **row** usually represents one observation or record.
- A **column** represents a variable or field recorded for observations.

The meaning of a row depends on the problem. It might represent one student, one house, one transaction, one customer, or one measurement at a particular time.

## 2. Observation / record / sample

An observation is one unit represented in the dataset.

In `student_performance.csv`, one row represents one student's recorded information for the teaching example.

Be precise about the unit of observation. A dataset containing transactions has one transaction per row; it does not necessarily have one customer per row. One customer may have many transactions.

## 3. Variables, fields, and columns

A variable is a characteristic or quantity that is recorded. In a DataFrame, variables are commonly represented by columns.

Examples:

- `study_hours`: study time, measured in hours.
- `attendance_pct`: attendance percentage.
- `previous_score`: score from an earlier assessment.
- `final_score`: final assessment score.

A column name alone is not enough to understand a variable. You also need its definition, unit, valid range, collection method, and time context.

## 4. Features (X) and target (y)

In a supervised machine-learning problem:

- **Features (X)** are the input variables supplied to a model.
- **Target (y)** is the outcome the model is trained to predict.

For a hypothetical task of predicting final score before the final assessment:

- Candidate features might include `study_hours`, `attendance_pct`, and `previous_score`.
- The target would be `final_score`.
- `student_id` is an identifier and should not automatically be treated as a predictive feature.

The role of a column depends on the prediction question and when the information is available. A variable recorded after the outcome occurs may cause target leakage if used as an input.

## 5. Identifiers are not automatically features

An identifier distinguishes records. Examples include student IDs, order IDs, invoice numbers, and database keys.

An ID may be numeric but that does not make it a meaningful measurement. For example, student ID 104 is not necessarily twice as much of anything as student ID 52.

Before using an identifier as a feature, ask:

1. Does its value represent a meaningful quantity or category?
2. Could it encode ordering, time, location, cohort, or another real signal?
3. Would that signal be available at prediction time?
4. Would the relationship generalize to new records, or is it an accidental pattern?

The safe starting point is to treat pure record identifiers as identifiers, not predictive features, until a valid reason is established.

## 6. Dataset dimensions

For a pandas DataFrame named `data`:

```python
data.shape
```

returns a tuple:

```text
(number_of_rows, number_of_columns)
```

Therefore:

```python
data.shape[0]  # number of rows / observations
data.shape[1]  # number of columns / variables
```

`data.shape[0]` returns a count, not the rows themselves.

Dimensions provide a quick structural check. They do not tell you whether the data is representative, correct, unbiased, or suitable for modelling.

## 7. Questions an engineer should ask

Before analysis, establish:

- What real-world entity or event does one row represent?
- What does each column mean?
- What are the units and valid ranges?
- When and how was each value collected?
- Which columns are identifiers, features, targets, timestamps, or metadata?
- Is the target actually available for the intended task?
- Are there multiple rows per entity?
- Are observations independent, or is there a time/group structure?
- What important information is not represented in the dataset?

## Key takeaway

A dataset is not just a rectangular table. It is a record of a real-world process. Understanding the observation unit, variable meanings, units, timing, and intended prediction task comes before selecting features or fitting a model.
