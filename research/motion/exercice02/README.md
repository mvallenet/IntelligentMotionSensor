# K02 · Label a visible cue

**Annotation exercise · Apply** · [Course](../../README.md) · [Answer template](../../ANSWER.md)

**Recall:** Why would torso lean matter if a gyroscope on the upper arm were perfect?

## Set the rule before seeing a sensor prediction

Read [Keijsers et al., Methods and Table 1](https://pmc.ncbi.nlm.nih.gov/articles/PMC6304590/). List one source of error for a side-view angle. Imagine a reviewer has already measured **forward upper-arm swing relative to the torso, from each rep’s starting pose**. Samples are 0.1 s apart.

For this exercise only, label a rep `flag` if swing reaches **at least 15° in two consecutive frames**. Record the first qualifying frame as onset. Label `clear` if the condition cannot be met. Use `uncertain` if a missing value could change the verdict. The threshold is fictional, with no coaching or medical significance.

| Rep | Frame 0 | Frame 1 | Frame 2 | Frame 3 | Frame 4 |
| --- | ---: | ---: | ---: | ---: | ---: |
| A | 0° | 8° | 18° | 9° | 2° |
| B | 0° | 15° | 16° | 11° | 3° |
| C | 0° | 7° | 17° | hidden | 6° |
| D | 0° | 8° | 14° | 14° | 1° |

## Make

1. Label all four reps, mark the supporting frames and explain the borderline cases. Recompute with a 14° threshold. What changed?
2. Rep B’s frame 0 is at video time 8.00 s. A shared marker occurs at 2.00 s on video and 2.35 s on the sensor clock. Assuming no clock drift, find B’s original onset in sensor time. How would a second marker help?
3. Write instructions for a second reviewer: camera view, required landmarks, independence from EMG, treatment of occlusion and how to handle disagreement.

**Submit:** a label sheet, alignment calculation and five reviewer instructions.

## Self-check

- **A** · You apply the same duration, inclusive boundary and missing-data rule to every rep and both thresholds.
- **B** · You distinguish onset from confirmation and show the offset with its sign and units.
- **C** · A second reviewer could reproduce the labels without seeing the wearable output. You keep uncertain reps identifiable.

[Next: K03 · Audit real curl data](../exercice03/README.md)
