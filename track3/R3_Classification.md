# R3 · Classification under MDR Rule 11 and AI Act Article 6

Track 3 · Metformin initiation and body weight · Michalis (WP3)

## 1. What is being classified

Two different things, kept apart:

- **A. The study**: `dataset.py`, `analysis.py` and the results they produce.
- **B. A hypothetical software function**: the clinical team turns our result into a prescribing rule inside their EHR.

## 2. The study is not a medical device

Under MDR Article 2(1), software is a medical device only if its manufacturer intends it for a specific medical purpose in human beings: diagnosis, prevention, monitoring, prediction, prognosis, treatment or alleviation of disease. The intended purpose is the one the manufacturer states (Article 2(12)).

The intended purpose of our code is to estimate the association between starting metformin and weight change in a synthetic cohort, for a university course. Its output is a table of estimates and intervals in a report. It informs no decision about any individual patient, it runs on synthetic data, and it is not placed on the market or put into service for care. It is therefore not a device, and Rule 11, which classifies software that already is a device, is never reached.

The AI Act does not make it high-risk either. It is not a product covered by the Annex I legislation and it is not in an Annex III use case, so Article 6 does not apply. It is also a fixed statistical procedure run once on a fixed dataset, not a system deployed to generate outputs for new inputs, and Article 2(6) excludes systems developed and put into service for the sole purpose of scientific research and development.

This answer does not change if the data were real. What would change is the data protection route, which is the subject of R1, not of device regulation.

## 3. The hypothetical: a prescribing rule in the EHR

The classification follows the intended purpose, so the first step is to write it down as the hospital would have to:

> Software integrated in the hospital EHR that, for an adult with type 2 diabetes or prediabetes, shows the expected change in body weight on metformin and recommends for or against starting it on that basis, to support the prescriber's decision.

### 3.1 MDR

- **Qualification.** The software is intended to provide information used for a therapeutic decision, so it has a medical purpose and is medical device software.
- **Rule 11.** Software that provides information used to take decisions with diagnostic or therapeutic purposes is class IIa by default. It is class IIb if those decisions may cause a serious deterioration of health or a surgical intervention, and class III if they may cause death or irreversible deterioration.
- **Our reading.** Class IIa as the starting point. Advice about weight alone is unlikely to cause serious deterioration. A rule that recommended starting metformin without checking contraindications, such as severe kidney impairment, could, and that would push it towards IIb.
- **The label does not matter.** Calling the function "just a reminder" does not remove it from Rule 11, because the classification follows what the information is used for.
- **Consequences.** Class IIa or above needs a notified body, a quality management system, clinical evaluation, technical documentation and post-market surveillance. A hospital building the function for its own use could rely on the in-house manufacture exemption in Article 5(5), under conditions (for example, no transfer to another legal entity, and a justification that no equivalent device on the market meets the need).

### 3.2 AI Act

It depends on how the rule is built.

- **Case (a): a rule written by people from our finding**, for example a fixed if-then statement. A system based on rules defined solely by natural persons is not an AI system (Article 3(1), recital 12). The AI Act does not apply, and MDR Rule 11 alone governs.
- **Case (b): a model trained on the hospital's EHR data that predicts each patient's weight change.** It infers outputs from its inputs, so it is an AI system. As a device in class IIa or above it needs a notified body, so it is a product covered by Annex I legislation that requires third-party conformity assessment, and Article 6(1) makes it **high-risk**. It would then have to meet the high-risk requirements: risk management, data governance, technical documentation (Annex IV), record-keeping, transparency, human oversight, accuracy, robustness and cybersecurity.
- **The boundary.** A regression with coefficients fitted to data sits close to the edge of the definition of an AI system. For planning, we treat case (b) as in scope.

## 4. Annex IV elements, applied to our work

| Annex IV element | What we have (the study) | What a real rule would still need |
|---|---|---|
| General description and intended purpose | The purpose statement in section 2. | The intended purpose in section 3, the users (prescribers), the EHR interfaces, versions and instructions for use. |
| Development process and design choices | Protocol v1 (target trial, committed 20 November before any outcome was computed) and the `amendments.md` log. | Design specification, the rationale for key choices, and the assumptions made (for example, no unmeasured confounding). |
| Data and data governance | Synthetic Lab 1 cohort; phenotypes with codes; weights outside 30 to 250 kg excluded (14 readings); Table 1, flow diagram and missingness; R2 quality label E. | Real data provenance, representativeness for the target patients, examination of bias (87 of the 203 metformin users were under 18 at first prescription), labelling procedures. |
| Validation, testing and metrics | Negative exposure control (amoxicillin), three negative control outcomes, an injected positive control, a sensitivity grid, bootstrap intervals. The metric is the interval width, about 19 kg. | External validation, performance metrics for individual predictions, signed and dated test reports. |
| Performance limits and foreseeable risks | Only effects above about 10 kg could be separated from zero; 69% to 74% of patients had no follow-up weight; weight readings are very noisy. | Performance by subgroup, foreseeable misuse (for example, use in children) and contraindications. |
| Human oversight | Cross-review of every change by pull request. | The prescriber decides, can override, and sees why the rule fired. |
| Risk management | Not done for the study. | A risk management system across the whole lifecycle. |
| Changes, monitoring, security, conformity | The git history records every change. | Monitoring of prescribing outcomes and drift, an update procedure, cybersecurity measures, the applicable standards and the declaration of conformity. |

## 5. Why our result could not support a rule

- **The result is inconclusive.** The pre-specified estimate is −7.0 kg (95% CI −16.7 to +2.4), from 11 initiators and 85 comparators. It is compatible with large weight loss, no change and a small gain.
- **The design could not detect a realistic effect.** Only effects above about 10 kg would separate from zero.
- **The controls were uninformative.** The amoxicillin control, which should show no effect, gave an interval as wide as the main result. The three negative control outcomes had 4, 0 and 1 events.
- **Weight is not the clinical reason for prescribing metformin.** A rule would need glycaemic outcomes and safety evidence, which this study does not have.
- **The data are synthetic.**

No intended purpose could be backed by this evidence. The correct regulatory outcome of this study is to report an estimate with its limits, not to deploy a rule.

## 6. Conclusion

The study is research and is not a medical device. If the same result were turned into a prescribing rule, the software would be a device under MDR Rule 11 (class IIa as a starting point, IIb if it could lead to serious harm), and it would also be a high-risk AI system under Article 6(1) if it were a model trained on EHR data. In either case the evidence in this study is far too weak to justify it.