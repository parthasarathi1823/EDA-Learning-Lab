# Module 02 exercises — numerical distributions

Use the notebook and dataset. Support answers with values, plots, and specific observations.

## A. Describe the distribution
1. For `study_hours`, report count, mean, median, standard deviation, minimum, Q1, median, Q3, and maximum.
2. Compare mean and median. What does the comparison suggest, and what does it not prove?
3. Describe the histogram's shape. Mention concentration, tails, gaps, or multiple peaks if visible.
4. Repeat the investigation for `commute_minutes`. Compare its shape with `study_hours`.

## B. Understand spread
5. Explain why range can change dramatically because of one extreme observation.
6. Compare standard deviation and IQR. Which is more resistant to extreme values, and why?
7. Explain why standard deviation is expressed in the original unit while variance is in squared units.
8. Use quantiles to describe the middle 50% of `attendance_pct`.

## C. Investigate potential outliers
9. Calculate Q1, Q3, IQR, and the 1.5×IQR fences for `study_hours`.
10. Identify values outside the fences. How many are there?
11. Pick one flagged record and investigate its context. Is it definitely erroneous? Explain.
12. Compare IQR flags with the boxplot. What does the boxplot reveal, and what does it hide?

## D. Engineering judgement
13. Which variables appear most skewed? Cite evidence from plots and statistics.
14. Would you replace the mean with the median when describing every variable? Why or why not?
15. Would you delete every IQR-flagged observation before machine learning? Defend your answer.
16. Write a short distribution report for three variables: evidence → interpretation → uncertainty → recommended next investigation.

## Practical deliverable
Complete the notebook with written interpretations. Do not stop at displaying `.describe()` or plotting histograms. Every plot must be followed by an interpretation and a possible engineering implication.
