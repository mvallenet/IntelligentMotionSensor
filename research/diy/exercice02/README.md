# D02 · Review a sleeve proposal

**Design review · Evaluate** · [Course](../../README.md) · [Answer template](../../ANSWER.md)

**Recall:** Which position, direction and spacing would be lost if your S01 drawing were replaced by the instruction “wear it over the biceps”?

## Challenge this fictional proposal

> Replace the commercial front end and the adhesive contacts with a homemade amplifier and a fabric sleeve at the same time. Leave the USB charger attached while wearing it. If the trace moves, the sleeve works. We can always swap to a pressure sensor and keep the same percentage.

Read [SparkFun’s “Power USB” warnings](https://learn.sparkfun.com/tutorials/getting-started-with-the-myoware-20-muscle-sensor-ecosystem/myoware-20-wireless-shield), the [fabric electrode demonstration](https://myoware.com/project/conductive-fabric-electrodes/) and the [force myography review](https://pmc.ncbi.nlm.nih.gov/articles/PMC6832981/). Check the body site and target in [Xiao & Menon’s abstract](https://pubmed.ncbi.nlm.nih.gov/30522877/) or its [indexed record](https://www.ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:30522877&resultType=core&format=json).

## Make

1. Write a **stop decision**. Identify the unsafe power connection. Quote or paraphrase the specific shield instruction accurately. Specify what must remain physically disconnected during charging, programming or wired debugging. State why battery power alone cannot clear a custom circuit for wear.
2. Sketch a comparison in which only one design feature changes at a time. Include a baseline, a disconnected bench check and a future fit comparison contingent on qualified safety review. List two properties to hold constant and one rejection criterion.
3. Explain the difference between muscle-related contact pressure (force myography, FMG) and local electrical activity. State what the wrist study investigated and which upper-arm claim remains untested.

**Submit:** a review memo with three sections: stop conditions, controlled comparison, alternative sensing. Perform no tests.

## Self-check

- **A** · The revised plan excludes all body connections during wired work and follows the shield-specific warning. It requires separate safety review before any future body contact.
- **B** · Your comparison can distinguish a mount change from a circuit change, with a way to reject a misleading trace.
- **C** · The comparison preserves site, signal and target differences. Swapping the sensing principle requires a new readout definition.

[Next: D03 · Design a log](../exercice03/README.md)
