# Worked checks · Open after your attempt

Open only the exercise you just tried. If your result differs, find the first step where it diverged. Keep your original work, explain the correction, and ask for a different example. For design and research tasks there are several defensible answers; the brief’s A–C criteria govern.

<details>
<summary>M01 · Anatomy</summary>

Check the drawing against [OpenStax §11.5](https://openstax.org/books/anatomy-and-physiology-2e/pages/11-5-muscles-of-the-pectoral-girdle-and-upper-limbs). Biceps lies in front and helps flex the elbow and supinate the forearm. Brachialis lies deeper; brachioradialis runs along the thumb side of the proximal forearm. Both help flex the elbow. Triceps behind the upper arm extends it. The deltoid acts at the shoulder.

</details>

<details>
<summary>M02 · External torque</summary>

The distances are 0.05, 0.30 and 0.15 m. Multiply each by 40 N: **2, 12 and 6 N·m**. During a static hold, opposing torques can balance even when each is large. With the shoulder fixed, flexors typically shorten on the lift, maintain length in a steady pause and lengthen under tension during a controlled descent. Recovering a single muscle’s force would require its own moment arm and the torque contributions of other structures.

</details>

<details>
<summary>M03 · Read the six cells</summary>

[Coratella et al., §§2.3, 2.6 and 3](https://pmc.ncbi.nlm.nih.gov/articles/PMC10054060/) report higher biceps nRMS during ascent than descent for every grip. Ascent: supinated > neutral > pronated. Descent: no statistically significant grip differences reported. That last result leaves uncertainty about the size of any differences.

The study used ten competitive bodybuilders, a cable tower, a bar for supinated and pronated grips and a rope for neutral. The reference used the central two seconds of a maximal voluntary isometric effort. A difference between bars describes a comparison across conditions. Where is form quality defined in that outcome?

</details>

<details>
<summary>E01 · Local voltage</summary>

Compare your chain with [CEDE’s distinction between activation and amplitude](https://cede.isek.org/faq/). More recruited units, changed firing rates, cancellation and pickup geometry can alter the relationship between the underlying activity and the measured voltage.

</details>

<details>
<summary>E02 · Window calculations</summary>

Signed means **0, 0 µV**; mean absolute values **3.50, 7.00 µV**. RMS values are `√(50/4) = 3.54 µV` and `√(200/4) = 7.07 µV`. Together `√(250/8) = 5.59 µV`. Averaging the two unrounded RMS values gives **5.30 µV** because it takes square roots before combining the windows. The single long window loses the timing of the increase.

</details>

<details>
<summary>E03 · Percentages</summary>

E03: A **90%**, B **110%**, C **75%** of their respective reference RMS amplitudes. B exceeds a submaximal comparison value. D is undefined; E needs a matched reference RMS. A maximal isometric reference would have to be measured and labeled as such. [Lawrence & De Luca](https://www.bu.edu/nmrc/files/2010/04/022.pdf) found a nonlinear relationship for the biceps in their isometric tests; these cases cannot establish force, fiber count or form.

</details>

<details>
<summary>S01 · Fit</summary>

S01: the midpoint is **10 cm from the elbow**. With 20 mm between centers, mark 9 and 11 cm in real units, 4.5 and 5.5 cm on paper. Compare the direction and separate wrist reference with [SENIAM](http://seniam.org/bicepsbrachii.html).

</details>

<details>
<summary>S02 · Sampling and artifacts</summary>

A’s 300 Hz Nyquist limit is below 400 Hz. A 400 Hz component can appear at 200 Hz; a later filter cannot recover its identity. B is a plausible starting point given the stated checks, with **100** and **500** samples respectively. The shorter window preserves more timing detail. C suggests clipping; reject affected peaks. For D investigate lead motion and set suspect windows aside. E has already lost the signed waveform.

</details>

<details>
<summary>S03 · Refit comparison</summary>

S03: A, B and C have lift medians **180, 225, 185 µV** or **90%, 90%, 74%**. Spreads are **4, 4, 52 percentage points** (`100 × (maximum − minimum) / reference`). A to B shows a 25% rise in both raw median and reference. The unchanged ratio is compatible with a change in recording scale. C needs investigation before interpreting its ratio. Three windows cannot establish long-term repeatability.

</details>

<details>
<summary>K01 · Relative angles</summary>

K01: `(flexion, swing)` in degrees: **A (10, 0), B (85, 0), C (85, 0), D (85, 18)**. Compare A/B and C/D. A torso observation resolves a different ambiguity from a forearm observation.

</details>

<details>
<summary>K02 · Annotation and timing</summary>

A clear, B flag (frames 1–2), C uncertain, D clear. At 14° D becomes a flag at frame 2. B’s original onset is `8.00 + 0.10 + (2.35 − 2.00) = 8.45 s` on the sensor clock. A later shared event can reveal changing clock offset.

</details>

<details>
<summary>K03 · Dataset coverage</summary>

K03: the [UCI example](https://doi.org/10.24432/C5WK63) contains **4,024 rows** across five names, with A–E totals **1,365, 901, 112, 276, 1,370**. B and C occur only for `pedro`, D only for `carlitos`. Holding out `pedro` removes B and C from development. Their absence makes a full five-class new-person test hard to interpret. Compare the [grouped extrema](motion/exercice03/summary.csv): the three `pedro` intervals overlap. These are inertial observations, with no sEMG channel.

</details>

<details>
<summary>R01 · Read the denominators</summary>

[Khan et al.](https://ieee-dataport.org/documents/bicep-detection-using-electromyography-and-3-axis-accelerometer-data) report **90.90% accuracy** for a random forest using EMG and accelerometer data. The public text alone cannot establish evaluation on unseen wearers. In [FitBack Figure 5](https://hcistudio.org/publication/karolus2021facilitating/karolus2021facilitating.pdf), the system identified roughly **46% of the post hoc bad executions**. Read across the bottom row in the rightmost matrix. Reviewers inspected EMG traces, so this reference shares information with the system. Neither result answers whether one biceps channel adds value over a motion baseline.

</details>

<details>
<summary>R02 · Evidence audit</summary>

R02: pick the most important sentence of your synthesis. Can you point to the exact observation in each paper? Name any step that only follows if your own setup behaves like theirs.

</details>

<details>
<summary>R03 · Errors and decision</summary>

With rep 11 set aside, `(true flags, missed flags, false alarms, true clears)` are **(1, 2, 1, 6)** and **(2, 1, 2, 5)**. Sensitivity goes from **1/3 to 2/3**, precision from **1/2 to 2/4**, and both accuracies equal the always-clear **7/10**. Reps 3, 4, 5 and 8 change. One extra catch costs one net extra false alarm, failing the fixed rule. Keep whole sessions or people separate according to the intended claim.

</details>

<details>
<summary>D01 · Data path</summary>

Trace a displayed number back to the converter. Is its reading in counts, output volts or input-referred µV? If you only saved an envelope, a proposed raw-waveform audit has no input.

</details>

<details>
<summary>D02 · Safety review</summary>

Read [the Wireless Shield warning](https://learn.sparkfun.com/tutorials/getting-started-with-the-myoware-20-muscle-sensor-ecosystem/myoware-20-wireless-shield) again: remove the shield from the sensor for charging and programming. Keep body connections disconnected during wired work. Neither battery operation nor a working bench trace establishes safety.

</details>

<details>
<summary>D03 · Interpret the log</summary>

Try explaining `100,410` with seconds and converter counts, then with milliseconds and µV. The header alone lets both interpretations through. Your invented log should rule out this ambiguity and make the fit and repetition traceable.

</details>

<details>
<summary>P01 · Scope</summary>

Underline the main verb of your claim. If it promises both an activity reading and form detection, which result would count as success if only one worked? Narrow the question until that conflict disappears.

</details>

<details>
<summary>P02 · Protocol</summary>

Imagine the entire second set has an unreadable video or a loose contact. Does your rule say what to exclude, whether the remaining evidence suffices and what would require another test?

</details>

<details>
<summary>P03 · Decision</summary>

Hand your decision rule to the tutor with the outcome labels hidden. If it cannot classify the three fictional outcomes from your stated thresholds, quality criteria and sample counts, identify the ambiguous sentence and rewrite it. A justified deferral is a valid outcome.

</details>

[Back to the exercises](README.md)
