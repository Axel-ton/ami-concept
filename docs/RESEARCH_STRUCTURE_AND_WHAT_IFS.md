# AMI Research Structure and What-If Scenarios

**Status:** Proposed research framework. All folders and examples below are placeholders until populated with sourced literature, defined hypotheses, measurements, and reproducible evidence.

This document organizes the Adaptive Material Intelligence (AMI) concept without implying that any proposed behavior has been demonstrated.

## 1. Structural tree

```text
ami-concept/
├── README.md
├── WHITEPAGE.md
├── DISCLAIMER.md
├── LICENSE.md
├── PROJECT_STATUS.md                 [placeholder]
├── CHANGELOG.md                      [placeholder]
├── VERSION                           [placeholder]
│
├── docs/
│   ├── problem-definition.md         [placeholder]
│   ├── terminology.md                [placeholder]
│   ├── core-hypotheses.md             [placeholder]
│   ├── conceptual-architecture.md     [placeholder]
│   ├── natural-system-analogies.md    [placeholder]
│   ├── material-system-options.md     [placeholder]
│   ├── information-flow-model.md      [placeholder]
│   ├── system-boundaries.md           [placeholder]
│   └── limitations-and-open-questions.md [placeholder]
│
├── research/
│   ├── literature-review/
│   │   └── README.md                  [placeholder]
│   ├── hypothesis-register/
│   │   └── README.md                  [placeholder]
│   ├── experiment-proposals/
│   │   └── README.md                  [placeholder]
│   ├── measurement-methods/
│   │   └── README.md                  [placeholder]
│   └── competing-explanations/
│       └── README.md                  [placeholder]
│
├── experiments/
│   ├── protocols/                     [placeholder]
│   ├── controls/                      [placeholder]
│   ├── raw-data/                      [placeholder]
│   ├── processed-data/                [placeholder]
│   └── reports/                       [placeholder]
│
├── evidence/
│   ├── observations/                  [placeholder]
│   ├── datasets/                      [placeholder]
│   ├── instrument-records/            [placeholder]
│   └── manifests/                     [placeholder]
│
└── validation/
    ├── falsification-criteria.md      [placeholder]
    ├── reproducibility-checklist.md   [placeholder]
    └── independent-review/            [placeholder]
```

The tree is a proposed organization, not a statement that these directories or artifacts already exist. Add files only when there is material to support them. Keep raw observations separate from processed data and interpretations.

## 2. Hypothesis record template

Use one record per testable claim.

- **ID:** AMI-HYP-000
- **Status:** UNTESTED
- **Question:** [What specific behavior is being investigated?]
- **Hypothesis:** If [controlled input], then [measurable outcome] will occur because [proposed mechanism].
- **Material/system:** [Precisely identify sample and configuration.]
- **Independent variable:** [What is changed?]
- **Dependent variable:** [What is measured?]
- **Controls:** [Baseline, negative control, and relevant positive control.]
- **Instrumentation:** [Instrument, calibration, sampling rate, and uncertainty.]
- **Alternative explanations:** [Known physical or environmental mechanisms.]
- **Falsification condition:** [What result would count against the hypothesis?]
- **Replication plan:** [Independent repeats and sample count rationale.]
- **Evidence:** [Links to protocol, raw data, analysis, and hashes.]
- **Reviewer / date:** [Placeholder]

Do not promote a hypothesis to supported merely because one observation is consistent with it. Record contradictory results and failed replications.

## 3. Illustrative what-if scenarios

These are thought experiments to help define research questions. They are not findings, performance claims, or evidence that AMI works.

### Scenario A — What if a material network changes its response after damage?

- **Question:** Does a network's measurable response change after a controlled portion is disconnected or damaged?
- **Possible observation:** Signal transmission, resistance, vibration response, or another predefined metric changes.
- **Competing explanations:** Simple loss of pathways, altered contact resistance, temperature change, or measurement artifact.
- **Test design:** Compare intact, deliberately altered, and sham-treated samples under the same input conditions.
- **Evidence needed:** Before/after measurements, controls, sample details, instrument calibration, and repeat trials.
- **Falsification:** No reproducible difference beyond measurement uncertainty, or the difference is fully explained by ordinary connectivity loss.

### Scenario B — What if environmental input changes the material's behavior?

- **Question:** Does a defined stimulus (for example, temperature, humidity, pressure, or light) produce a repeatable change?
- **Possible observation:** A measured electrical, mechanical, optical, or chemical property shifts.
- **Competing explanations:** Known material response, sensor drift, hysteresis, or uncontrolled ambient variation.
- **Test design:** Apply controlled stimulus levels, randomize test order where practical, and include an unstimulated control.
- **Evidence needed:** Stimulus logs, environmental baselines, sensor calibration, time-series data, and uncertainty estimates.
- **Falsification:** The effect cannot be replicated or disappears after correcting for instrument and environmental effects.

### Scenario C — What if multiple simple elements produce a system-level response?

- **Question:** Does an interconnected sample exhibit a measurable behavior not present in isolated components?
- **Possible observation:** A defined system-level response differs from the sum or prediction of individual components.
- **Competing explanations:** Ordinary network effects, nonlinear material properties, geometry, or unmodeled coupling.
- **Test design:** Compare isolated elements, connected elements, and a matched control with the same material quantity and geometry where possible.
- **Evidence needed:** Component-level baselines, network topology, model predictions made before testing, and full system measurements.
- **Falsification:** The observed response is adequately predicted by established component and network behavior.

### Scenario D — What if the system is exposed to noisy or conflicting inputs?

- **Question:** How does the measured response change as input noise or competing signals increase?
- **Possible observation:** A predefined signal-to-noise, stability, or error metric changes with noise level.
- **Competing explanations:** Filtering, shielding, saturation, ordinary redundancy, or instrument limitations.
- **Test design:** Use known input signals and controlled noise levels; compare against a reference system.
- **Evidence needed:** Input and output recordings, noise spectrum, calibration, and repeatable analysis.
- **Falsification:** No advantage over the reference system, or any apparent advantage is attributable to conventional filtering or measurement bias.

### Scenario E — What if the behavior does not scale?

- **Question:** Does a response observed in a small sample persist when sample dimensions or network size change?
- **Possible observation:** The response remains stable, weakens, strengthens, or changes regime as scale changes.
- **Competing explanations:** Boundary effects, manufacturing variation, heat transfer, geometry, or changes in material composition.
- **Test design:** Predefine multiple scales and hold relevant composition and measurement conditions constant.
- **Evidence needed:** Dimensions, fabrication records, environmental conditions, uncertainty, and comparable measurements across scales.
- **Falsification:** The effect fails to reproduce at larger scales or is explained by a scale-dependent conventional mechanism.

### Scenario F — What if the apparent behavior is an artifact?

- **Question:** Could the claimed response be produced by the instrument, wiring, environment, operator, or analysis method?
- **Possible observation:** A sham sample or disconnected setup produces a similar signal.
- **Test design:** Blind or automate measurement where practical; include sham runs, disconnected controls, independent instruments, and preregistered analysis.
- **Evidence needed:** Control results, instrument logs, raw data, analysis scripts, and a record of exclusions.
- **Falsification:** The effect is reproduced by the control or disappears under independent measurement.

## 4. Evidence and interpretation labels

Use explicit labels in reports:

- **ESTABLISHED:** Supported by cited, relevant scientific literature.
- **HYPOTHESIS:** A proposed explanation not yet tested in this project.
- **PROPOSED:** An experiment or design not yet performed.
- **OBSERVED:** A recorded measurement, without asserting its cause.
- **REPLICATED:** Reproduced under a documented protocol.
- **CONTRADICTED:** Evidence conflicts with the stated hypothesis.
- **UNRESOLVED:** Available evidence cannot distinguish explanations.

A measurement is not automatically evidence of intelligence, learning, memory, or computation. Those terms require operational definitions and tests that distinguish the claimed property from ordinary material response.

## 5. Research integrity rules

1. Preserve raw data unchanged; store processed data separately.
2. Record sample identity, preparation, environment, instrument, calibration, and operator or automation details.
3. State uncertainty, missing data, exclusions, and failed trials.
4. Define success and falsification criteria before interpreting results.
5. Cite external scientific work and distinguish it from original hypotheses.
6. Do not describe a proposed experiment as completed.
7. Do not infer intelligence or agency from responsiveness alone.
8. Have important results independently reviewed and, where feasible, replicated.

## 6. Immediate next steps

1. Write a precise problem definition in `docs/problem-definition.md`.
2. Create a small, prioritized hypothesis register.
3. Review relevant peer-reviewed literature and record competing explanations.
4. Select one narrow hypothesis with a practical, safe, measurable experiment.
5. Publish a protocol before collecting data.
6. Record results whether positive, negative, or inconclusive.

**Current conclusion:** AMI remains a conceptual research framework in this repository. This structure is intended to make future work testable, traceable, and falsifiable—not to imply that a material-based intelligence system has been built.
