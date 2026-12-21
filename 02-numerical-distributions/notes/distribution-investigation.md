# Distribution investigation: an engineering guide

A numerical variable should be investigated through four connected questions:

1. **Centre:** Where are values typically located?
2. **Spread:** How different are observations from one another?
3. **Shape:** Is the distribution roughly symmetric, skewed, multimodal, or otherwise structured?
4. **Tails and unusual values:** Are there rare/extreme observations, and are they valid?

## Centre
- Mean: arithmetic average; sensitive to extreme values.
- Median: 50th percentile; more resistant to extremes.
- Mode: most frequent value; especially useful for discrete/categorical variables, though continuous measurements may have few exact repeats.

A large mean–median difference can be a clue about skew or influential extremes, not a complete diagnosis.

## Spread
- Range: maximum minus minimum; uses only two observations.
- Variance: average squared deviation from the mean (population definition); sample variance uses `n - 1` in the denominator.
- Standard deviation: square root of variance, expressed in the original unit.
- Quantiles: values below which a stated proportion of observations fall.
- IQR: Q3 − Q1; spread of the middle 50% and relatively resistant to extremes.

Be explicit about whether a statistic is population or sample based. Pandas `Series.var()` and `Series.std()` default to sample statistics (`ddof=1`).

## Shape and skew
- Approximately symmetric: left and right sides have broadly similar shape.
- Right-skewed: a longer/heavier right tail; often mean > median.
- Left-skewed: a longer/heavier left tail; often mean < median.
- Multimodal: more than one concentration/peak, potentially indicating subgroups or mixed processes.

Do not infer shape from mean and median alone. Inspect a plot and the context.

## Histograms
A histogram groups values into bins. Bin width and bin boundaries affect the visible shape. A histogram is useful for concentration, gaps, skew, multiple peaks, and tails, but it does not show individual records.

## Boxplots and IQR rule
A standard boxplot shows median, quartiles, and whiskers. A common exploratory flagging rule is:
- lower fence = Q1 − 1.5 × IQR
- upper fence = Q3 + 1.5 × IQR

Values outside the fences are potential outliers under this rule. They are not automatically errors and are not automatically removed. Investigate units, collection process, domain constraints, subgroup structure, and whether the value is plausible.

## Engineering decision discipline
For every unusual pattern, write:
- evidence: the statistic/plot/records that raised the question;
- possible explanations: measurement error, valid rare case, mixed population, unit issue, or natural variation;
- impact: what could happen if the observation is retained or removed;
- next action: retain, verify, correct with evidence, flag, or defer.

Avoid decisions such as “high variance means drop the column” or “boxplot outlier means delete row.” Spread and unusualness require context.
