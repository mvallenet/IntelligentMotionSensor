# K01 · Find a blind spot

**Counterexample drawing · Analyze** · [Course](../../README.md) · [Answer template](../../ANSWER.md)

**Recall:** In the two M01 poses, where could a motion sensor stay almost still throughout a strict curl?

## Learn

Try [lesson 06 · Relative motion](../../../lessons/0006-relative-motion.html), then inspect [Laidig et al., Figure 3](https://www.mdpi.com/1424-8220/22/24/9850). An inertial measurement unit (IMU) typically includes an accelerometer and a gyroscope. Estimating a segment’s orientation requires processing and calibration.

In this **simplified side view**, all three directions point downward at zero and rotate forward in the same positive direction. The torso arrow runs shoulder to hip. Use `forearm − upper arm` for elbow flexion and `upper arm − torso` for forward swing relative to the body. The given angles are already estimated.

| Frame | Torso | Upper arm | Forearm |
| --- | ---: | ---: | ---: |
| A | 0° | 0° | 10° |
| B | 0° | 0° | 85° |
| C | 18° | 18° | 103° |
| D | 0° | 18° | 103° |

## Make

1. Draw four stick figures with a sensor fixed halfway down the upper arm. Compute both relative angles for each.
2. Find two frames with the same upper-arm direction and different elbow flexion. Find another pair where the arm directions agree yet relative swing differs. Explain what each pair rules out for an upper-arm orientation reading alone.
3. For each of these outputs, name the additional observation you need: elbow excursion, swing relative to the torso, local electrical activity. State a limitation of a single side view.

**Submit:** your labeled image, angle table and three recommendations. Limit the argument to these frame orientations; an actual IMU also records motion over time.

## Self-check

- **A** · The drawings use a common zero, clear joints and a fixed sensor site. Both angle columns are reproducible.
- **B** · Each counterexample holds one observation constant while changing the desired answer.
- **C** · Each output has an appropriate observation and a stated restriction on what can be inferred.

[Next: K02 · Label a visible cue](../exercice02/README.md)
