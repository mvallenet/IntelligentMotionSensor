# Curl wearable resources

Use the exercise’s reading target first. This index is for checking a claim, finding a method or resolving a disagreement with a tutor.

## Knowledge

### Muscles and mechanics

- [OpenStax, Anatomy and Physiology 2e, §11.5](https://openstax.org/books/anatomy-and-physiology-2e/pages/11-5-muscles-of-the-pectoral-girdle-and-upper-limbs) — Figures 11.25–26 and the sections on the humerus and forearm locate the muscles in M01.
- [OpenStax, §10.4](https://openstax.org/books/anatomy-and-physiology-2e/pages/10-4-nervous-system-control-of-muscle-tension) — Use the contraction types for a loaded pause and “Motor Units” for the link between nerve impulses and muscle fibers.
- [OpenStax, College Physics 2e, §9.6](https://openstax.org/books/college-physics-2e/pages/9-6-forces-and-torques-in-muscles-and-joints) — Figure 9.25 and Example 9.4 distinguish the external load from the muscle force needed for equilibrium.
- [Coratella et al., curl grips and excitation (2023)](https://pmc.ncbi.nlm.nih.gov/articles/PMC10054060/) — Compare §§2.3–2.6 with Figure 3. Check what changed along with hand position in this cable experiment.

### Electrical activity and measurement

- [CEDE FAQ](https://cede.isek.org/faq/) — Read the questions about activation versus amplitude, reference values, replacing electrodes and between-session repeatability.
- [CEDE amplitude normalization](https://cede.isek.org/collect-data/) — Methods 2 and 3 explain two possible denominators. Use these definitions when naming a readout.
- [Lawrence & De Luca, EMG and force (1983, PDF)](https://www.bu.edu/nmrc/files/2010/04/022.pdf) — Compare the biceps and finger muscle curves in Figure 1. Check the contraction conditions before extrapolating.
- [McManus, De Vito & Lowery, surface EMG tutorial (2020)](https://pmc.ncbi.nlm.nih.gov/articles/PMC7594523/) — Table 3 on noise, Figures 8 and 10 on sampling and filtering, Figure 11 on amplitude. Use the walking example to study how processing changes a trace.
- [SENIAM biceps brachii placement sheet (HTTP)](http://seniam.org/bicepsbrachii.html) — The placement procedure specifies landmarks, posture, spacing and reference location for a paper diagram.
- [CEDE-Check](https://cede.isek.org/matrix/cede-check/) — Use the reporting categories to audit which details of a proposed EMG test another person could reproduce.

### Motion, labels and validation

- [Keijsers et al., video and elbow angles](https://pmc.ncbi.nlm.nih.gov/articles/PMC6304590/) — Methods and Table 1 show how to compare camera measurements against a goniometer. This study does not validate our proposed swing rule.
- [Laidig et al., inertial elbow tracking (2022)](https://www.mdpi.com/1424-8220/22/24/9850) — Figure 3 and §§3–4 show two segments and the calibration problem.
- [Chua et al., compensatory movement in curls (preprint)](https://arxiv.org/html/2402.11421v2) — Use Figure 7 and §§V-C–V-E to look for movements a biceps-only sensor might miss.
- [Velloso & Ugulino, UCI curl dataset (2013)](https://doi.org/10.24432/C5WK63) — Download the example CSV for K03. Check which participants and classes are actually in the file.
- [Khan, Rudraraju & Rajaguru, IEEE DataPort description](https://ieee-dataport.org/documents/bicep-detection-using-electromyography-and-3-axis-accelerometer-data) — The public abstract and instructions identify the inputs and target behind an accuracy claim. No account or file download required for R01.
- [Karolus et al., FitBack (2021, PDF)](https://hcistudio.org/publication/karolus2021facilitating/karolus2021facilitating.pdf) — Read §§4.1–4.6 and Figure 5 for template feedback and three ways to judge one rep.
- [Scheurer et al., person-specific and independent models (2020)](https://www.mdpi.com/1424-8220/20/13/3647) — Compare random windows, held-out trials and held-out participants in §§3–4.
- [Confusion matrix convention](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.confusion_matrix.html) and [grouped validation](https://scikit-learn.org/stable/modules/cross_validation.html) — Check row versus column denominators and what must stay together when testing a prediction.

### DIY comparisons

- [SparkFun’s MyoWare sensor guide](https://learn.sparkfun.com/tutorials/getting-started-with-the-myoware-20-muscle-sensor-ecosystem/myoware-20-muscle-sensor) and [example code](https://github.com/sparkfun/SparkFun_MyoWare_Code_Examples) — Check RAW, RECT and ENV against what a logger can actually read. These are implementation examples.
- [SparkFun’s Wireless Shield, “Power USB”](https://learn.sparkfun.com/tutorials/getting-started-with-the-myoware-20-muscle-sensor-ecosystem/myoware-20-wireless-shield) — Read the manufacturer’s disconnect warnings before evaluating any proposed power path.
- [Charles Grassin, OpenEMG](https://charleslabs.fr/en/project-OpenEMG+Arduino+Sensor) and [MyoWare conductive-fabric sleeve](https://myoware.com/project/conductive-fabric-electrodes/) — Inspect the circuit blocks and the forearm mount as two separate design ideas. Neither establishes the safety or performance of a new upper-arm device.
- [Force myography review](https://pmc.ncbi.nlm.nih.gov/articles/PMC6832981/) and [Xiao & Menon, wrist sensing during curls (abstract)](https://pubmed.ncbi.nlm.nih.gov/30522877/) — Compare contact pressure and load prediction with electrical sensing. If PubMed requires cookies, use the [Europe PMC abstract record](https://www.ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:30522877&resultType=core&format=json).

### Learning design

- [Bloom, Learning for Mastery (1968, PDF)](https://files.eric.ed.gov/fulltext/ED053419.pdf) — “Operating Procedures” explains formative checks and targeted corrective work.
- [University of Florida, revised Bloom taxonomy](https://citt.it.ufl.edu/resources/course-development/the-learning-process/designing-the-learning-experience/blooms-taxonomy/) — The six cognitive processes guide the progression from labeling to designing.
- [IES practice guide (PDF)](https://ies.ed.gov/ncee/wwc/Docs/PracticeGuide/20072004.pdf) — Recommendations 1–3, 5 and 7 inform the delayed recall, worked examples, sketches and explanations.

## Wisdom (Communities)

- [International Society of Electrophysiology and Kinesiology](https://isek.org/) — Look under Resources for tutorials and events. A useful question for a practitioner: “What check would make you reject my proposed refit comparison?” Share a de-identified sketch or protocol only, and only by choice.

## Gaps

No evidence here validates a particular homemade strap, guarantees body-contact safety or sets a universal threshold for “good form.” Thresholds in the exercises are fictional design constraints. A later hardware phase needs an independent safety review and actual repeatability measurements.
