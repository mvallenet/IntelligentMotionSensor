# D03 · Design a log someone else can interpret

**Data design · Create** · [Course](../../README.md) · [Answer template](../../ANSWER.md)

**Recall:** Which time offset did K02 require? Which two meanings of “reference” did S01 distinguish?

## Inspect a failed handoff

A fictional logger prints these three lines. A teammate wants to compare reps across a refit.

```csv
time,biceps
100,410
101,418
102,397
```

Use the [CEDE-Check reporting categories](https://cede.isek.org/matrix/cede-check/) and [SparkFun’s output modes](https://learn.sparkfun.com/tutorials/getting-started-with-the-myoware-20-muscle-sensor-ecosystem/myoware-20-muscle-sensor). Work on paper or in plain text. These values have no recoverable metadata.

## Make

1. Explain four incompatible interpretations the snippet permits. Identify one fact you could never recover by looking at more of these numbers alone.
2. Invent a **new synthetic example**: a setup note, four sample rows and two rep annotations. Give each field a unit or definition. Include run/fit identifiers, time origin, sample rate, signal mode, units, gain or calibration status, filters, placement, reference task and value, grip, load and tempo. Keep the setup note separate from changing values.
3. Include a missing sample or invalid contact and an uncertain video label. Show how to align sensor and video clocks, assign a valid sample to a rep and exclude a compromised comparison. Explain why a derived percentage alone would make this investigation harder.

**Submit:** the miniature log and a short reconstruction by a fictional second reader. Use invented IDs only.

## Self-check

- **A** · You separate unknown original metadata from newly invented data. Another reader can interpret units and processing.
- **B** · IDs, sample intervals, reference and time alignment agree across setup, samples and annotations.
- **C** · Missing data, bad contact or uncertain labels stay visible. A reader can explain exactly which comparison is blocked.

Ask for the **DIY defense** after review. [Next: P01 · Choose a claim](../../scope/exercice01/README.md)
