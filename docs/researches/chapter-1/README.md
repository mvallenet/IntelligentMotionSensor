# Chapter 1: What can a biceps-curl wearable measure?

Start with what the arm does, then learn what skin electrodes and motion sensors can tell you about a curl. Read the suggested sections in order and use each checkpoint to check your understanding. No hardware is needed for this chapter. The final section turns the reading into a candidate scope for the first prototype.

## 1. Muscles, movements, and curl mechanics

**Map the arm.** Elbow flexion bends the elbow; forearm supination turns the palm up with the elbow bent. The **biceps brachii** at the front of the upper arm helps do both. The **brachialis** underneath it and the **brachioradialis** on the thumb side of the upper forearm also help bend the elbow. The **deltoid** at the shoulder can help steady or move the upper arm. The **triceps brachii** at the back of the upper arm extends the elbow.

- [OpenStax Anatomy and Physiology 2e, §11.5](https://openstax.org/books/anatomy-and-physiology-2e/pages/11-5-muscles-of-the-pectoral-girdle-and-upper-limbs) — Read “Muscles That Move the Forearm” and find the flexors and extensors in Figure 11.25. Then find the deltoid under “Muscles That Move the Humerus.”
- [OpenStax College Physics 2e, §9.6](https://openstax.org/books/college-physics-2e/pages/9-6-forces-and-torques-in-muscles-and-joints) — Look at Figure 9.25 and the “Strategy” and “Discussion” in Example 9.4. **Torque** is the turning effect of a force about the elbow. The same dumbbell can exert different torque at different forearm angles because the perpendicular distance from the elbow to gravity’s line of pull changes. A hold can require muscle force even though net torque is zero.
- [Coratella et al. (2023), a curl experiment](https://pmc.ncbi.nlm.nih.gov/articles/PMC10054060/) — Read §2.3 and Figure 2 for the grips and phases, then §3 and Figure 3. In 10 male competitive bodybuilders doing cable curls, the biceps electrical signal was larger on the way up than on the way down for all three grips. During the lift, palm-up also gave a larger signal than palm-down or neutral in this setup.

On the **lift**, the elbow flexors shorten under load (concentric). During controlled **lowering**, they lengthen while resisting the load (eccentric). In a **hold**, the elbow angle stays fixed (isometric). A biceps electrical reading is separate from the mechanical torque at the elbow.

**Checkpoint:** Why can your elbow flexors be working even when the dumbbell is held still?

## 2. What sEMG measures and what 90% of a reference means

**Surface electromyography (sEMG)** records electrical activity through the skin. A typical channel records the voltage difference between two sensing electrodes. A pair over the biceps picks up overlapping electrical pulses from active muscle fibers in its pickup area, mainly from superficial sources. It can also pick up nearby muscles (crosstalk). The amplitude can track changes in local electrical activity under comparable conditions.

- [OpenStax Anatomy and Physiology 2e, §10.4](https://openstax.org/books/anatomy-and-physiology-2e/pages/10-4-nervous-system-control-of-muscle-tension) — Read “Motor Units” and “The Frequency of Motor Neuron Stimulation.” A motor unit is a motor neuron and the fibers it controls. The nervous system can recruit more units or change how fast they fire; a single sEMG amplitude does not tell you how much each of those mechanisms contributed.
- [CEDE project FAQ](https://cede.isek.org/faq/) — Read “What is the difference between muscle activation and EMG amplitude?” and “What is a reference value?” Look for why the trace cannot count active fibers and why the chosen reference defines the percentage.
- [CEDE amplitude normalization guide, based on Besomi et al. (2020)](https://cede.isek.org/collect-data) — Start with methods 2 and 3. Compare a standardized maximal hold, a maximal voluntary isometric contraction (**MVIC**), with a standardized submaximal task, such as a hold at a fixed angle and load using less than maximal effort. Each sets a different reference.
- [Lawrence and De Luca (1983), original EMG–force study (PDF)](https://www.bu.edu/nmrc/files/2010/04/022.pdf) — Read “Results” and Figure 1. In their fixed-angle tests, the biceps EMG–force curve was nonlinear: a doubling of EMG amplitude did not imply a doubling of force. That curve does not calibrate a moving curl.

**% of reference = 100 × measured EMG amplitude ÷ reference EMG amplitude.**

For example, 180 µV divided by 200 µV, using the same amplitude measure, is **90% of the reference EMG amplitude**. Name the reference: “% of MVIC EMG amplitude” for a maximal hold, or “% of session reference” for a standardized submaximal hold. State how you chose the reference value, such as the average amplitude during the steady part of a hold.

A moving curl can exceed 100% because the movement and the static reference are different tasks.
Likewise, 90% is a ratio to that reference. It does not mean 90% of maximum force, 90% of muscle fibers active, or good curl form.

**Checkpoint:** If the EMG amplitude rises from 180 µV to 220 µV against that same 200 µV reference, what does 110% tell you?

## 3. How a wearable gets a trustworthy signal

- [SENIAM biceps brachii placement guide (HTTP)](http://seniam.org/bicepsbrachii.html) — Read “Recommended sensor placement procedure.” Find the line from the elbow crease to the inner edge of the bony tip of the shoulder (medial acromion). The guide locates the sensing pair one-third of the way from the elbow crease along that line, aligned with it and spaced 20 mm apart. Note the starting posture, fixation, and wrist reference site.
- [McManus, De Vito, and Lowery (2020), surface EMG tutorial](https://www.frontiersin.org/journals/neurology/articles/10.3389/fneur.2020.576729/full) — Read “Noise in EMG Recordings” (Table 3), “EMG Signal Sampling and Analog-to-Digital Conversion (A/D Conversion)” (Figure 8), “Filtering” (Figure 10), and “Surface EMG Amplitude Features (Time Domain)” (Figure 11).
  - **Artifacts:** Movement at the skin–electrode contact, a tug on a lead, or electrical interference can change the trace. Compare relaxed rest and repeated contractions. Look for sudden spikes and clipping (flat peaks where the signal hits the recording limit) in the raw trace; a smooth output can hide these problems.
  - **Raw to amplitude:** The raw waveform swings above and below its baseline. Once centered at zero, rectifying takes its absolute value; smoothing that result gives an amplitude **envelope**. Moving **RMS** (root mean square) is another amplitude estimate: square the samples in a short window, take their mean, and then take its square root. A longer window smooths more but can blur changes between phases.
  - **Sampling and filters:** Sampling takes readings at regular intervals. The sampling rate must exceed twice the highest frequency you intend to keep. A low-pass anti-aliasing filter before sampling suppresses faster components that would masquerade as slower ones; later filtering cannot undo that mix-up. Band-pass filtering keeps a range of frequencies and attenuates content outside it.
- [CEDE project FAQ: processing, electrode replacement, and repeatability](https://cede.isek.org/faq/) — Read “What steps can I take to support high-quality normalized EMG amplitude data?”, “What do I do if electrodes must be replaced during data collection (e.g., because of malfunctioning)?”, and “What is between-session repeatability?”

**Check the refit.** Use the same processing for the reference and the curls, and document placement, contact, and the reference task. After removing and refitting the wearable, repeat the reference and compare curls done with the same load, grip, and pace.

Small changes in electrode position or contact can change the reading for the same effort. Normalization can reduce some differences; comparing repeated recordings before and after refitting shows how much the readings still vary.

**Checkpoint:** If your usual reference hold reads higher after a refit, what would you check before interpreting that as a change in muscle activity?

## 4. Match the motion measurement to the question

Define one visible deviation for one curl style. For a strict dumbbell curl, one candidate is **the upper arm swings forward relative to the torso**. Compare three ways to observe a rep:

| What you want to observe | Practical starting point | Where it falls short |
| --- | --- | --- |
| Upper-arm swing | Side-view video with the torso and upper arm visible, or an upper-arm inertial measurement unit (IMU) when torso motion is limited | A single IMU sees upper-arm motion in space and cannot tell whether the torso moved with it. |
| Elbow range, rep count, or lifting and lowering times | Side-view video or a forearm IMU for rep timing. For elbow angle, track both segments with video or two calibrated IMUs. | An IMU only on the upper arm can miss strict reps because that segment may barely move. |
| Relative biceps electrical activity | One sEMG channel over the biceps, aligned in time with the rep | The channel does not reliably label a motion fault or measure how much load other muscles carried. |

- [Keijsers et al. (2018), measuring elbow range of motion using photographs and movies](https://pmc.ncbi.nlm.nih.gov/articles/PMC6304590/) — In Methods and Table 1, see how the researchers compared camera-based angle measurements to a joint-angle instrument (goniometer). For our pilot, video can label visible events independently of the wearable. A single view is limited to the movement it can see.
- [Laidig et al. (2022), inertial motion tracking of the elbow](https://www.mdpi.com/1424-8220/22/24/9850) — Read Sections 3–4 and Figure 3. An accelerometer responds to movement and gravity, while a gyroscope measures rotation rate. The study puts one IMU on each arm segment and estimates joint angles from their relative orientations.
- **Deep dive:** [Chua et al. (2024), fatigue-induced compensatory movements in biceps curls](https://arxiv.org/html/2402.11421v2) — Read Figure 7 and Sections V-C to V-E. The lab found changes in shoulder motion under fatigue using motion capture and eight sEMG channels. Think about how a biceps-only sensor could miss a change elsewhere in the arm.

**Checkpoint:** Pick one visible cue. Which segments must you observe, and how would you label the cue without looking at the EMG?

## 5. See what similar projects demonstrated

- **Closest hardware:** [Khan et al. (2023), Detection of Bicep Form Using Myoware and Machine Learning: abstract and dataset description](https://ieee-dataport.org/documents/bicep-detection-using-electromyography-and-3-axis-accelerometer-data) — Read “About the Dataset.” The ten-volunteer prototype used both a MyoWare sensor and an accelerometer. Look for how readings from different people overlapped and what adding motion data gave the model. The reported accuracy describes that combined system in their experiment.
- **Closest feedback design:** [Karolus et al. (2021), FitBack: EMG-based biofeedback during physical activity (PDF)](https://hcistudio.org/publication/karolus2021facilitating/karolus2021facilitating.pdf) — Read Sections 4.3–4.7 and Figure 5. The prototype compared biceps and deltoid traces with a personal template. It matched 46% of reps later judged incorrect from the EMG recordings. Look at how the feedback was displayed and how the team decided which reps counted as incorrect.
- **Explore without hardware:** [Velloso and Ugulino (2013), weightlifting motion dataset](https://doi.org/10.24432/C5WK63) — The example CSV contains five scripted curl variations and only motion data. If you want to plot an example, the header starts on line 4. Pick one `user_name` and inspect `gyros_forearm_x` alongside the `classe` label. Check how often each label occurs before interpreting overall accuracy.

**Checkpoint:** For each project, write down the sensors, the definition of a “correct” rep, and how the team checked its predictions. Which design idea could we borrow, and which claim would still need testing?

## 6. Compare the DIY routes

- **See the signal path:** [SparkFun’s MyoWare code examples](https://github.com/sparkfun/SparkFun_MyoWare_Code_Examples) show how firmware reads an analog value and streams it to a plotter. A module approach leaves the strap, enclosure, logger and analysis open to DIY while keeping the initial sensing circuit fixed.
- **Build more yourself:** [Charles Grassin’s OpenEMG design](https://charleslabs.fr/en/project-OpenEMG+Arduino+Sensor) explains the amplifier and filter stages and links to KiCad files and parts lists. Advancer Technologies’ [conductive-fabric electrode sleeve](https://myoware.com/project/conductive-fabric-electrodes/) is an example of a reusable forearm mount. A custom circuit and a new electrode material each need testing against a known setup; a forearm demo does not validate biceps measurements.
- **Read before future on-body work:** The “Power USB” section of [SparkFun’s MyoWare Wireless Shield guide](https://learn.sparkfun.com/tutorials/getting-started-with-the-myoware-20-muscle-sensor-ecosystem/myoware-20-wireless-shield) explains why it recommends battery power and wireless logging while worn. For a future pilot, keep body electrodes disconnected during USB programming or charging. An open schematic alone does not establish electrical safety for body-contact hardware.
- **Optional alternative:** [Xiao and Menon (2019), force myography during biceps curls](https://www.sciencedirect.com/science/article/abs/pii/S0021929018308704) — Read the abstract. Force myography senses pressure changes where a band contacts the limb. This study investigated wrist pressure signals across dumbbell loads; it did not measure biceps electrical activity or grade form.

**Checkpoint:** Which part would you most like to build yourself: the strap and electrode mount, the sensing electronics, or the logger and analysis? Which existing design could serve as a comparison?

## 7. Turn the reading into a first scope

Write a short scope note before choosing parts:

1. **Question:** Choose one first output: a biceps activity trace, one form cue, or a comparison to see whether EMG adds information beyond motion.
2. **Protocol:** Specify whose reps are in scope, one curl variation, one grip and load, and the lift and lower phases. Decide whether comparisons need to work only within a set, after refitting, or across workouts.
3. **Evidence:** Sketch the future test. For a trace, compare rest and a repeatable reference hold, then repeat matched sets before and after refitting the band. Record timestamps, signal mode and settings, electrode placement, and grip, load and tempo. For a form cue, define it in advance, label reps from synchronized side-view video, then compare motion alone with motion plus EMG on separate sets or sessions. Mark unclear reps or poor contact as such.
4. **Success and limits:** State what result would make the output useful, what would make it inconclusive, and what the device would not claim. A personal, same-session trace and a classifier that works for an unseen wearer are different goals.

For the validation step, read Sections 3–4 of [Comparing Person-Specific and Independent Models](https://www.mdpi.com/1424-8220/20/13/3647). The authors show how randomly splitting neighboring samples can inflate performance. Keep whole trials together and reserve unseen people if the claim is meant to apply to new wearers.

**Proposed starting hypothesis:** For one person doing a fixed dumbbell curl, a single biceps channel can yield a useful repeatable activity trace when aligned with side-view video. Check that first; treat form flags and comparisons across workouts as separate claims.
