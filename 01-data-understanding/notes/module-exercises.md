# Module 01 — Exercises and Deliverables

Complete these after reading the notes and running the notebook. Write your answers in your own words. Do not simply copy printed output.

## A. Dataset understanding

1. What does one row represent in this dataset?
2. Explain the meaning of each column and its unit, where applicable.
3. Which column is an identifier? What evidence supports that interpretation?
4. If the task is to predict `final_score`, identify the target and plausible candidate features.
5. Why should `student_id` not automatically be included as a feature?
6. What information would you want to know from the person who collected this dataset before trusting it?

## B. Interpret pandas output

7. Explain the two values returned by `data.shape`.
8. What is the difference between `data.shape` and `data.shape[0]`?
9. What can `data.head()` tell you? What can it not tell you?
10. Why might `data.sample(5, random_state=42)` be useful?
11. What is the difference between `data.dtypes` and `data.info()`?
12. What does a non-null count tell you? What does it not tell you?
13. What do the mean, standard deviation, quartiles, and maximum in `describe()` tell you?
14. Why is a numeric dtype not proof that a column is a meaningful numeric feature?

## C. Engineering judgement

15. Identify at least three questions or potential risks you would investigate before modelling.
16. If `student_id` and `final_score` are both numeric, why might it still be wrong to use both as model inputs?
17. What could go wrong if the first five rows are treated as representative of the entire dataset?
18. Why should you investigate missing values and duplicates before deciding to remove or fill anything?

## D. Practical notebook deliverable

In the notebook:

- Run every code cell.
- Add your interpretation below the relevant outputs.
- Complete the TODO prompts.
- Add a final Markdown cell titled `My Initial Data Assessment`.
- In that cell, summarize the dataset, candidate target/features, limitations, and next questions.

## Completion standard

Your work should demonstrate interpretation, not just execution. A notebook full of code outputs without explanations is incomplete.
