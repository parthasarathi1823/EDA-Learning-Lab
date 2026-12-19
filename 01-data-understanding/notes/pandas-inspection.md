# First-Level Dataset Inspection with pandas

This note explains what common pandas inspection operations show, why they are useful, and what they do not prove.

Assume the CSV is loaded into a DataFrame called `data`:

```python
import pandas as pd

data = pd.read_csv("../data/student_performance.csv")
```

Run the notebook from its own folder so the relative path above resolves. If you run code from another working directory, adjust the path accordingly.

## 1. `head()` and `tail()`

```python
data.head()       # first 5 rows by default
data.head(10)     # first 10 rows
data.tail()       # last 5 rows by default
```

Use these to inspect the beginning and end of a dataset. They help check whether loading appears sensible and reveal obvious formatting or ordering issues.

Limitation: the first or last few rows may not represent the whole dataset.

## 2. `sample()`

```python
data.sample(5, random_state=42)
```

Returns a random sample of five rows. This can reveal records that are not near the beginning or end.

`random_state` makes the sample reproducible: using the same seed with unchanged data and settings gives the same sample.

Limitation: a small sample can miss rare categories, unusual records, or data-quality problems.

## 3. `shape`

```python
data.shape
data.shape[0]
data.shape[1]
```

Returns the number of rows and columns, then lets you access each count separately.

Dimensions do not reveal column meanings, missingness patterns, data validity, or representativeness.

## 4. `columns`

```python
data.columns
```

Shows column labels. Inspect names for spelling, consistency, accidental spaces, and ambiguous naming.

Column names are labels, not full documentation. You still need to understand definitions and units.

## 5. `dtypes`

```python
data.dtypes
```

Shows the data type pandas currently assigns to each column.

Common types include:

- `int64`: integer values.
- `float64`: floating-point values.
- `object`: often strings or mixed Python objects.
- `bool`: Boolean values.
- `datetime64[ns]`: datetime values when parsed as datetimes.

A pandas dtype describes how values are represented in memory; it does not guarantee that the values are semantically correct. An integer column might be an ID, a category code, or a measured quantity.

## 6. `info()`

```python
data.info()
```

Provides a compact structural summary, including:

- number of rows (index range),
- number of columns,
- column names,
- non-null counts,
- dtypes,
- memory usage.

Compare each non-null count with the total row count to notice possible missing values.

Important: `info()` reports non-null counts, not whether every non-null value is valid. A score of 900 may be non-null but invalid if the permitted range is 0–100.

## 7. `describe()`

```python
data.describe()
```

By default, summarizes numeric columns with statistics such as count, mean, standard deviation, minimum, quartiles, and maximum.

For a broader summary including non-numeric columns:

```python
data.describe(include="all")
```

Interpret statistics in context. For example, a minimum attendance of -5 would be suspicious if attendance is a percentage.

Limitation: summary statistics do not explain why a value is unusual or whether it is an error.

## 8. Missing values and duplicates: initial checks

```python
data.isna().sum()
data.duplicated().sum()
```

- `isna().sum()` counts missing values in each column.
- `duplicated().sum()` counts rows considered duplicates across all columns by default.

These are initial diagnostics, not instructions to delete or fill anything. Duplicate rows may or may not be errors depending on what one row is supposed to represent.

## 9. Categorical summaries

```python
data["program"].value_counts()
data["program"].nunique()
```

- `value_counts()` counts occurrences of each value.
- `nunique()` counts distinct values (excluding missing values by default).

For a categorical variable, these help reveal category frequencies and unexpected labels.

## 10. A disciplined inspection order

A useful first pass is:

1. Load the data.
2. Check `shape`.
3. Inspect `head()`, `tail()`, and a random `sample()`.
4. Read `columns` and `dtypes`.
5. Inspect `info()`.
6. Inspect numeric summaries with `describe()`.
7. Check missingness and duplicate rows.
8. Write down questions before changing the data.

## Key takeaway

Inspection methods provide different views of the same dataset. No single method proves that data is clean or suitable for machine learning. Combine structural output with domain understanding and explicit questions.
