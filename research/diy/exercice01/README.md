# D01 · Draw two signal paths

**Block diagrams · Analyze** · [Course](../../README.md) · [Answer template](../../ANSWER.md)

**Recall:** Which raw signal problems in S02 could disappear from view after smoothing?

## Investigate

Open [lesson 08 · What reaches the logger?](../../../lessons/0008-diy.html). Compare the [MyoWare module outputs](https://learn.sparkfun.com/tutorials/getting-started-with-the-myoware-20-muscle-sensor-ecosystem/myoware-20-muscle-sensor) and [example firmware](https://github.com/sparkfun/SparkFun_MyoWare_Code_Examples) with the amplifier and filters in [OpenEMG](https://charleslabs.fr/en/project-OpenEMG+Arduino+Sensor).

**Paper only.** A published circuit is an object of study. Its existence cannot establish electrical safety for body contact.

## Make

1. Draw two routes from a skin voltage difference to a time-stamped number: an off-the-shelf sensing module and a custom analog front end. Mark amplification, filtering, conversion to numbers, amplitude estimation and storage. Distinguish documented blocks from your proposed additions.
2. At each boundary label what is available: raw waveform, rectified waveform, envelope, digital counts or calibrated units. Show where an output choice would prevent redoing E02. What would let you convert counts back to an input voltage?
3. Shade what you could build yourself on each path. Compare access to raw data, calibration effort, safety evidence and one failure you could investigate using only simulated input on a disconnected bench. Identify one specialized part or tool and justify why it might be needed.

**Submit:** one two-route image with a legend, plus your comparison and a linked source location for each route. No wiring or purchases.

## Self-check

- **A** · Both routes follow data from contact to storage. You mark which processing steps occur before and after digitization.
- **B** · Your labels distinguish a device output from an input-referred voltage. You name the information lost in the envelope.
- **C** · The DIY trade-off includes testability, calibration and unresolved safety questions. You keep the architecture open.

[Next: D02 · Review a sleeve proposal](../exercice02/README.md)
