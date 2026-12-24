# R03 · Score a detector

**Blind scoring exercise · Evaluate** · [Course](../../README.md) · [Answer template](../../ANSWER.md)

**Recall:** What was the danger of holding out `pedro` in K03? What could go wrong if you randomly split neighboring rows instead?

## Make

Read [Scheurer et al., §§3–4](https://www.mdpi.com/1424-8220/20/13/3647) and revisit [lesson 07](../../../lessons/0007-errors.html). For this synthetic comparison, a positive means **the reviewer saw the predefined swing cue**. Before scoring, use this fictional requirement: adopt the extra channel only if it catches at least one additional true flag and adds **no** false alarms on the same scorable reps.

| Rep | Independent video | Motion only | Motion + sEMG |
| --- | --- | --- | --- |
| 1 | flag | flag | flag |
| 2 | clear | clear | clear |
| 3 | clear | flag | clear |
| 4 | flag | clear | flag |
| 5 | clear | clear | flag |
| 6 | clear | clear | clear |
| 7 | flag | clear | clear |
| 8 | clear | clear | flag |
| 9 | clear | clear | clear |
| 10 | clear | clear | clear |
| 11 | uncertain | flag | clear |

1. Count uncertain reps separately. For each detector build a confusion matrix with **video in rows**. Show sensitivity, precision and accuracy as fractions and percentages. Compare accuracy with always saying `clear`.
2. Identify exactly which reps changed. Apply the requirement using **counts** of true and false flags. Explain how a different cost of missed cues might change a future rule. Keep today’s rule fixed.
3. Two wearers each have two sessions of three sets. Propose separate development and test assignments for a later session of a known wearer, then for a new wearer. Where do you choose the threshold? What stays together? What coverage problem must you check?

**Submit:** both matrices, arithmetic, decision and two split diagrams. This tiny table is practice data; it cannot establish a product’s performance.

## Self-check

- **A** · Each matrix reconciles with the same scored reps, and you identify the excluded rep. All denominators and the baseline are explicit.
- **B** · You connect the decision to changed errors and the original requirement, even if a headline metric is unchanged.
- **C** · Each split matches its claim, protects the test set from tuning and checks for missing classes.

Ask for the **evidence defense** after review. [Next: D01 · Draw two signal paths](../../diy/exercice01/README.md)
