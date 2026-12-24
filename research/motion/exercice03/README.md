# K03 · Audit real curl data

**Dataset investigation · Analyze** · [Course](../../README.md) · [Answer template](../../ANSWER.md)

**Predict:** If one curl variation appears for only one person, how might a classifier appear successful without learning the movement?

## Investigate

Download the example ZIP from [Velloso & Ugulino’s UCI record](https://doi.org/10.24432/C5WK63). Open the CSV in a spreadsheet, starting at **line 4** for the header. Each row is a sensor observation. Compare `user_name`, `classe` and `gyros_forearm_x`. Keep the original file unchanged.

1. Build a pivot table: rows = user, columns = class, values = count of rows. Include totals and show zero cells. Which labels occur for just one wearer? Compare the actual sample size with the catalog entry.
2. Filter to `pedro`. For each observed label, find the minimum and maximum of `gyros_forearm_x`. Mark the three intervals on a common axis. Can a single cutoff cleanly separate these classes? Do overlapping ranges settle what an entire time series could do?
3. Imagine reserving all of `pedro` for testing and using everyone else for training. Which test labels disappear from training? Explain the difference between a missing training class and an unfamiliar person. Identify one wearable claim for which this file lacks the required signal.

**Submit:** table, range sketch or chart, method and a four-sentence verdict. Cite the file and filters. No classifier required.

**If the download fails:** use the [local grouped extract](summary.csv). Sum its `rows` field in the pivot, since each line already groups a person and class. Disclose that you used the extract. It contains grouped counts and extrema calculated from Velloso & Ugulino’s UCI example, under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The catalog describes 39,242 observations from six people.

## Self-check

- **A** · The table reconciles with the file you analyzed. You distinguish observations, repetitions and participants.
- **B** · The intervals use one participant, one channel and the units as supplied. You bound the conclusion to this feature.
- **C** · You name the absent classes, the resulting limitation and something these inertial data cannot validate.

Ask for the **motion defense** after review. [Next: R01 · Cross-examine two prototypes](../../evidence/exercice01/README.md)
