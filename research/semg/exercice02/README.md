# E02 · Measure a waveform

**Hand calculation · Apply** · [Course](../../README.md) · [Answer template](../../ANSWER.md)

**Predict:** Which has a larger average signed voltage: a signal fixed at zero or one that spends equal time at +50 and −50 µV?

## Learn

[Lesson 03 · Window size](../../../lessons/0003-window-size.html) and [McManus et al., Figure 11 and “Surface EMG Amplitude Features”](https://pmc.ncbi.nlm.nih.gov/articles/PMC7594523/) show ways to summarize a centered waveform. For samples `−2, +2` µV the mean is zero, the mean absolute value is 2 µV and the root mean square (RMS) is `√((4 + 4) / 2) = 2 µV`.

## Make

Here are eight **synthetic, already centered** values in µV. The vertical line separates two equal windows:

```text
−3, +3, −4, +4   |   −6, +6, −8, +8
```

1. Redraw the samples around zero. Underneath, plot the rectified values (absolute magnitudes). Label the axes.
2. For each half show the signed mean, mean absolute value and RMS. Then calculate a single RMS for all eight samples. Keep two decimal places.
3. Would averaging the two short RMS values give the same answer? Explain using the order of operations. If the boundary were a phase change, what would the long window hide?

**Submit:** the plots, a table with formulas and a two-sentence recommendation for seeing a fast change. These tiny windows are for arithmetic only.

## Self-check

- **A** · Your plot preserves time order and distinguishes the raw signs from the rectified values.
- **B** · You show the sum of squares, sample count and square root before rounding; the final unit is µV.
- **C** · You explain the difference between the two ways of combining windows and the trade-off between smoothness and timing.

[Next: E03 · Repair the 90% display](../exercice03/README.md)
