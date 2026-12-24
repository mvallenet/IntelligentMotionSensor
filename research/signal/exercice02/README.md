# S02 · Reject a bad recording

**Troubleshooting · Analyze** · [Course](../../README.md) · [Answer template](../../ANSWER.md)

**Recall:** What information did the long RMS window hide in E02? Could the envelope reveal every original sample?

## Learn

Open [lesson 05 · Sampling](../../../lessons/0005-sampling.html). In [McManus et al.](https://pmc.ncbi.nlm.nih.gov/articles/PMC7594523/), use Table 3 for artifacts, Figure 8 for aliasing and Figure 10 for filtering. A converter can only report values within its range. Repeated flat peaks at that limit suggest clipping.

## Make

The brief calls for a **raw** signal that retains content through **400 Hz**. For each fictional log, mark `usable for this goal`, `investigate` or `reject`. Identify the observation, a possible cause and a check or change for a future recording. Say what cannot be repaired offline.

| Log | Information available |
| --- | --- |
| A | 600 samples/s; analog input contains 400 Hz. A teammate offers a digital filter after capture. |
| B | 2,000 samples/s; verified analog anti-alias filtering passes the desired band and attenuates content by the Nyquist limit; no suspicious peaks. |
| C | Same as B, but peaks repeatedly flatten at the converter’s highest code during lifts. |
| D | Same as B, but narrow spikes at rest coincide with a moving lead in the observation log. |
| E | Only a smoothed envelope at 100 samples/s is available. |

For B, compute how many samples fit in 50 ms and 250 ms. Choose a window to inspect a brief transition. Sketch where analog filtering, digitizing and RMS belong.

**Submit:** five diagnoses, two counts and a three-stage diagram.

## Self-check

- **A** · You compare the sampling limit with the desired band and locate the anti-alias filter on the correct side of the converter.
- **B** · Your diagnoses distinguish aliasing, clipping, suspected motion artifact and lost raw detail. You identify one uncertainty in a diagnosis.
- **C** · You show the conversion from milliseconds to samples and explain your timing trade-off.

[Next: S03 · Investigate a refit](../exercice03/README.md)
