# E03 · Repair the 90% display

**Calculate and rewrite · Evaluate** · [Course](../../README.md) · [Answer template](../../ANSWER.md)

**Recall:** What did squaring the samples achieve in E02? What would change if you used a peak instead of RMS?

## Learn

Try [lesson 04 · Change the reference](../../../lessons/0004-reference.html). Compare methods 2 and 3 of the [CEDE normalization guide](https://cede.isek.org/collect-data/). In [Lawrence & De Luca, Figure 1 and Results (PDF)](https://www.bu.edu/nmrc/files/2010/04/022.pdf), check the biceps curve and the type of contraction.

## Make

The fictional display says **“90% muscle activity — excellent form.”** All valid entries below use the same channel, gain, filtering and RMS window. The session reference is a standardized submaximal hold.

| Case | Rep RMS | Reference |
| --- | ---: | ---: |
| A | 180 µV | 200 µV |
| B | 220 µV | 200 µV |
| C | 180 µV | 240 µV |
| D | 180 µV | 0 µV |
| E | 180 µV | 200 µV **peak** |

1. Calculate `100 × rep RMS / reference RMS` where justified. For every other row, specify what to display and why.
2. Write the new display text for A, then a short tooltip explaining B and C. Name the reference task and describe how to select a repeatable reference window. Explain how a maximal isometric reference would change the label.
3. Explain to the product designer why force, fiber recruitment and form would each require evidence beyond this ratio. Use the paper for one of the three arguments.

**Submit:** the annotated table, display, tooltip and three arguments. No physical reference tests.

## Self-check

- **A** · Each case has a justified ratio or refusal. Your rule handles a value above 100%, a zero and a mismatched statistic.
- **B** · The denominator is reproducible and named on screen. Cases A and C isolate the effect of changing it.
- **C** · You explain all three limits and identify the experiment behind your force argument.

Ask for the **sEMG defense** after review. [Next: S01 · Draw a repeatable fit](../../signal/exercice01/README.md)
