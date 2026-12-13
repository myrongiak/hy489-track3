# Metformin initiation and body weight: an observational study in a synthetic hospital cohort

**Track:** 3 · **Group:** B - Nikiforos csd5077, Myron csdp1488, Michalis csd4818 · **Date:** 13 December 2026

## 0. Summary

We asked whether starting metformin is followed by a change in body weight in the Lab 1 synthetic hospital cohort. We emulated a target trial with a new-user design and committed the protocol on 20 November 2026, before computing any outcome. Thirty-six initiators were compared with 324 non-initiators, adjusting for ten pre-specified baseline covariates, with patient-level bootstrap intervals and negative and positive controls run through the same pipeline. Only 11 initiators and 85 non-initiators had a follow-up weight. The adjusted change was −7.0 kg (95% CI −16.7 to +2.4), and every sensitivity analysis also included zero. The amoxicillin control gave an equally wide interval and the negative control outcomes had almost no events, so the design could not separate an effect from bias. Comparing with the data generator afterwards showed that the true effect is zero, so we produced no false finding, but an interval about 19 kg wide could not have detected a realistic effect. The limit a reader must know: the result is uninformative, not evidence of no effect.

# Part I: the technical work

## 1. The question

**Among adults with type 2 diabetes or prediabetes, is starting metformin followed by a change in body weight, compared with comparable patients who were not started?**

The question matters because new users of a drug differ from non-users before treatment, so an apparent effect on an outcome can be produced by who gets the drug. The Week 9 example (antihypertensives and blood pressure) shows a naive comparison giving the wrong sign. Weight is also a clinically relevant outcome for a drug prescribed in diabetes.

We chose it from the brief's candidate questions. Myron's `feasibility.py` counted, without reading any outcome value, how many new users of each drug had a measurement before and after starting. Statin → total cholesterol had only 14 to 38 such patients, because cholesterol is measured about once every 6.5 years. Antihypertensive → emergency visits had only 10 events. Metformin → body weight had 68 to 132, because weight is recorded at every visit. The question did not change after the plan.

## 2. The data

**Files and columns.** We used the five Lab 1 CSV files in `labs/lab01/data/`, which describe 1,174 patients and end on 2026-09-25: `patients.csv` (identifier, birth and death dates, sex), `conditions.csv` (code and start date, for diagnoses), `medications.csv` (code, start date, number of dispenses and the coded reason for the prescription), `encounters.csv` (start dates) and `observations.csv` (body weight, LOINC 29463-7, and smoking status, LOINC 72166-2). Blood pressure, cholesterol and HDL were used only in the Week 9 example and in the feasibility counts, not in the analysis. The codes for every concept are in `phenotypes/codes.csv`.

**What is wrong with the data, and why it matters here:**

- **The problem list misses most diabetes.** Type 2 diabetes appears on the problem list for 192 patients, as the reason for a prescription for 203, in either source for 353, and in both for only 42 (12% agreement). Hypertension agrees in 23%. The two sources describe different populations, so the choice of phenotype moves the answer.
- **Prescriptions are not linked to diagnoses.** 150 of the 203 metformin users have no diabetes or prediabetes diagnosis by their first prescription, and 87 were under 18. This removes most initiators from the primary population.
- **Visits are rare, and weight is recorded only at visits.** 68% of eligible patients have no encounter at all in the follow-up window, so most have no follow-up weight.
- **Weight is very noisy.** Two weights of the same adult taken at most two years apart differ by a median of 14.1 kg, and 14 readings outside 30 to 250 kg were excluded.
- **Key confounders are not recorded.** HbA1c, the main reason for starting metformin, is not among the observations, and there is no height, so no BMI.

## 3. Method

**Design.** We emulated the target trial in `protocol.md` (eligibility, treatment strategies, assignment, outcome, follow-up start and end, causal contrast, analysis plan) with a **new-user design**. The protocol was committed on 20 November 2026 at 19:08, before any outcome was computed. The git history is the proof.

- **Initiators** enter on the day of their first-ever metformin prescription (exposure definition E1; E2 requires at least two dispenses).
- **Non-initiators** need an index date too, so they enter at the first encounter at which they meet every eligibility criterion and have not yet been prescribed metformin. A non-initiator who later starts metformin is censored on that day. The same person can then also enter as an initiator, as in a sequence of target trials. This happens for 31 of the 36 initiators, so we resample patients, not rows, in the bootstrap.
- **Eligibility, checked on each patient's own index date:** age 18 or over, at least 365 days of record, type 2 diabetes or prediabetes on the problem list (population P1; P2 also accepts a prescription reason of type 2 diabetes), a body weight in the baseline year, no pregnancy in the baseline year, and alive.
- **Immortal time.** The clock starts at each patient's own index date in both arms, and nobody is counted as treated before their prescription.
- **Covariates** are measured only on or before the index date: age, sex, baseline weight, obesity, hypertension, hyperlipidaemia, type 2 diabetes versus prediabetes, smoking status, year of index and number of baseline encounters, each with two definitions where relevant (`phenotypes/covariates.md`).
- **Outcome O1** is the first weight in days +90 to +730 after index, before the end of follow-up, minus the last weight in the year before index. Alternatives are O2 (the weight nearest day 365, minus the mean baseline weight) and O1 restricted to days +90 to +365.
- **Follow-up** ends at the earliest of 730 days, death, end of data, a pregnancy, or, for non-initiators, a first metformin prescription. The causal contrast is an intention-to-treat analogue (initiating versus not initiating).

**Analysis** (`analysis.py`, written with AI assistance, reviewed by Myron and Nikiforos, and declared in `CONTRIBUTIONS.md`). We computed:

1. the naive difference in mean weight change (initiators minus non-initiators);
2. the primary adjusted estimate, a linear regression of weight change on treatment plus the ten protocol covariates, with smoking as dummy variables;
3. a stratified estimate by age band and baseline weight band, as in `lectures/week09/study.py`;
4. 95% percentile bootstrap intervals (2,000 resamples, fixed seed) that resample patients, so that a patient in both arms stays together;
5. the controls, through exactly the same pipeline: three negative control outcomes (acute pharyngitis, chronic sinusitis, otitis media, analysed as risk differences), a negative control exposure (starting amoxicillin, outcome O1) and a positive control that subtracts 2 kg and 5 kg from the initiators' outcome;
6. a sensitivity grid over every combination of exposure (E1, E2), population (P1, P2) and outcome (O1, O2, O1 to day 365), plus type 2 diabetes only;
7. an immortal-time demonstration (mortality, whole cohort), comparing the naive "ever treated, clock from first encounter" version with the correct one.

**What started from course code and what we added.** `cohort.py` and `study.py` gave the pattern: the naive difference, stratification, negative controls and the immortal-time idea. We kept the naive and stratified estimators and added regression, the new-user cohort construction with index dates for both arms (`dataset.py`), the patient-level bootstrap, the controls and the sensitivity grid.

**Alternatives we rejected.**

- Statin → cholesterol and antihypertensive → emergency visits, for too few patients or events (section 1).
- Antihypertensive → blood pressure as the positive control, because `study.py` shows no such effect in this cohort once age is taken into account.
- P2 as the primary population. Non-initiators can only be identified by a diagnosis, whereas initiators can also be identified by their prescription's reason, so P2 admits initiators by a route that comparators do not have. P1 is primary and P2 a sensitivity analysis.
- Using the last weight per patient, as `cohort.py` does. It discards timing, which this design needs.

## 4. Results

**Who is in the study.** (`outputs/flow.md`, `outputs/table1.md`, `outputs/missingness.md`.) Of 203 patients with a first metformin prescription, 150 had no type 2 diabetes or prediabetes diagnosis by that date, 15 were under 18 and 2 had a pregnancy in the baseline year, leaving **36 initiators**. Of 1,154 patients with an encounter before any metformin, 324 became **non-initiators**. Under P2, 110 initiators are eligible.

| Baseline characteristic (metformin, E1, P1) | Initiators (n = 36) | Non-initiators (n = 324) | SMD |
|---|---|---|---|
| Age, years | 45.1 | 32.2 | +0.72 |
| Female | 58.3% | 56.5% | +0.04 |
| Baseline weight, kg | 72.9 | 75.0 | −0.14 |
| Type 2 diabetes (vs prediabetes) | 47.2% | 42.9% | +0.09 |
| Hypertension, diagnosis | 33.3% | 26.2% | +0.16 |
| Obesity, diagnosis | 11.1% | 6.8% | +0.15 |
| Hyperlipidaemia, diagnosis | 16.7% | 5.6% | +0.36 |
| Smoking: no record | 25.0% | 42.9% | −0.38 |
| Year of index | 2001.6 | 1994.4 | +0.39 |
| Encounters in baseline year | 1.4 | 1.1 | +0.50 |

Most covariates have |SMD| ≥ 0.1, so the unadjusted comparison is not interpretable.

**Missing outcome** (P1):

| Arm | n | O1 measured | O1 missing | No encounter in follow-up |
|---|---|---|---|---|
| Initiators | 36 | 11 | 25 (69%) | 23 (64%) |
| Non-initiators | 324 | 85 | 239 (74%) | 223 (69%) |

The complete-case analysis therefore describes patients who came back, not everyone who started.

**Main estimate and sensitivity analyses** (`outputs/results.csv`). Weight change in kg, initiators minus non-initiators, with 95% bootstrap intervals:

| Analysis | Initiators / non-initiators | Naive | Adjusted |
|---|---|---|---|
| **Main: E1, P1, O1, ten protocol covariates** | 11 / 85 | −8.4 (−23.3 to +6.8) | **−7.0 (−16.7 to +2.4)** |
| Additional: five covariates (not pre-specified) | 11 / 85 | −8.4 (−23.3 to +6.8) | −8.0 (−15.4 to −0.8) |
| Stratified by age band and weight band | 11 / 85 | n/a | −3.8 (−14.6 to +7.6) |
| E1, P1, O2 | 5 / 52 | −4.7 (−15.2 to +6.9) | −7.2 (−22.4 to +8.1) |
| E1, P1, O1 to day 365 | 6 / 42 | −10.7 (−33.8 to +7.5) | −9.6 (−30.4 to +7.4) |
| E1, P2, O1 | 31 / 85 | −1.8 (−11.8 to +7.5) | −0.3 (−7.5 to +6.7) |
| E1, P2, O2 | 19 / 52 | −0.1 (−9.4 to +9.6) | +1.6 (−9.1 to +13.1) |
| E1, P2, O1 to day 365 | 15 / 42 | +0.6 (−14.0 to +13.8) | −0.9 (−14.4 to +11.7) |
| E2, P2, O1 (post-index dispenses) | 26 / 85 | −1.2 (−11.6 to +8.7) | −0.1 (−7.5 to +7.6) |
| E2, P2, O2 (post-index dispenses) | 15 / 52 | +0.2 (−10.0 to +10.9) | +3.0 (−7.5 to +14.2) |
| E2, P2, O1 to day 365 | 13 / 42 | +2.0 (−13.5 to +15.9) | −0.4 (−13.5 to +10.5) |
| Type 2 diabetes only (E1, P1, O1) | 7 / 36 | −13.5 (−34.4 to +10.2) | +0.2 (−14.6 to +15.6) |

E2 gives the same result as E1 in P1, because all 11 initiators with an outcome have at least two dispenses. Every pre-specified analysis includes zero. The one interval that excludes zero comes from the five-covariate model, which was chosen after Table 1 and is reported only as an additional result.

**Controls** (same pipeline, adjusted estimates):

| Control | Initiators / comparators | Result |
|---|---|---|
| Negative control exposure: amoxicillin, outcome O1 | 13 / 83 | −3.0 kg (−14.1 to +8.2); naive −6.7 (−20.6 to +6.5) |
| Negative control outcome: acute pharyngitis | 36 / 324 | risk difference +0.06 (−0.00 to +0.15); 4 events in total |
| Negative control outcome: chronic sinusitis | 36 / 324 | 0 events |
| Negative control outcome: otitis media | 36 / 324 | 1 event |
| Positive control: −2 kg injected into metformin initiators | 11 / 85 | −9.0 (−18.7 to +0.4) |
| Positive control: −5 kg injected into metformin initiators | 11 / 85 | −12.0 (−21.7 to −2.6) |
| Extra: −5 kg injected into amoxicillin initiators | 13 / 83 | −8.0 (−19.1 to +3.2) |

The amoxicillin control, which should give zero, has an interval as wide as the main result. The three negative control outcomes have too few events to test anything. The positive control moves the estimate by exactly the injected amount, because the model is linear. It checks the code, not the design. What matters is that with −5 kg the extra amoxicillin interval still includes zero.

**Immortal time** (`outputs/immortal_time.csv`, mortality, whole cohort, unadjusted):

| Version | Exposed deaths / person-years | Unexposed deaths / person-years | Rate ratio |
|---|---|---|---|
| Naive (ever treated, clock from first encounter) | 13 / 10,637 | 55 / 44,703 | 0.99 |
| Correct (time before first prescription is unexposed) | 13 / 6,043 | 55 / 49,297 | 1.93 |

The 4,594 person-years before the first prescription are what the naive version counts as treated time. The 1.93 is not a drug effect: it is unadjusted, and it rests on 13 exposed deaths. It shows how much one definition changes the answer.

**Comparison with the generator.** After the results were final, Nikiforos read `labs/lab01/gen_dataset.py` (with AI assistance). Every body weight is drawn independently at each encounter as Normal(74, 15), with no link to metformin, age or the previous weight, so **the true effect is zero**. Prescriptions are assigned at random, which explains why 150 of 203 metformin users have no diabetes diagnosis and 87 were children. Our pre-specified estimate includes zero, so the design did not produce a false finding. The five-covariate estimate, whose interval excluded zero, would have been one.

## 5. What did not work

- **Our first model looked significant and the pre-specified one did not.** We first ran a five-covariate model, chosen after seeing Table 1, which gave −8.0 kg (−15.4 to −0.8). A review showed it was not the model in the protocol. The pre-specified ten-covariate model gives −7.0 (−16.7 to +2.4). Since the true effect is zero, the first result would have been a false positive. This is the reason to pre-specify.
- **The negative control outcomes tested nothing.** Pharyngitis, sinusitis and otitis had 4, 0 and 1 events in total. With so few events the risk differences are uninformative.
- **The negative control exposure was uninformative.** Amoxicillin gave −3.0 kg (−14.1 to +8.2) after adjustment, as wide as the main result. It does not show bias, but it cannot rule it out.
- **The positive control first ran on the wrong dataset.** The injection was implemented on amoxicillin users and labelled "truth = −2", while the amendment said metformin initiators and the correct expected value was the uninjected estimate minus 2. Nikiforos spotted it, and we corrected the code and the label. Even corrected, a constant subtraction only checks the code.
- **The population definition removed most initiators.** Requiring a diabetes or prediabetes diagnosis on the problem list leaves 36 of 203, and 11 with an outcome.
- **Deviations from the protocol.** Two changes were made after the commit and before any outcome (the positive control aligned with the plan on 20 November, and two negative control outcomes added on 24 November). Three further deviations appeared during the analysis: the additional five-covariate model, the immortal-time demonstration run on mortality instead of weight (immortal time is a time-to-event problem), and the finding that E2 uses dispensing information recorded after the index date, so it is biased by design. All are logged in `amendments.md`; the last three were recorded on 13 December, after the results had been seen, with the date of the analysis they refer to.
- **A design asymmetry we could not remove.** Non-initiators are censored when they start metformin, while initiators are not censored when they stop. This is closer to a per-protocol rule for one arm and could bias the estimate, because those who are censored are not a random subset. We report it as a limitation.
- **The stratified analysis has no naive counterpart,** and several cells of the age by weight grid hold only one arm, so they are skipped.

## 6. If the data were real

**What would break.** The generator assigns prescriptions at random and draws weights independently, so a real cohort would behave very differently: indication would drive prescribing, and weights would be correlated over time. The confounding by indication that the Week 9 example shows would then be present in our estimates, and the controls would matter more. The mortality demonstration would also need adjustment.

**What we would need before believing a result on real patients** (with AI assistance):

- **Many more initiators with follow-up.** Only 11 contribute to the main estimate. A real study needs a population defined from more than the problem list (for example, from prescriptions, laboratory results and visits together).
- **An outcome measured on a schedule.** 69% of initiators and 74% of comparators have no weight after index, so the result describes patients who returned. We would need regular weights, or an analysis that weights for missingness.
- **The confounders that matter.** HbA1c, time since diagnosis and other drugs are not in the data, and the arms differ strongly at baseline (initiators are about 13 years older).
- **Controls that can fail.** A negative control outcome with enough events, and a positive control with an effect that really exists in the data. Comparing with the generator after the results, as we did, is the closest we can come.
- **A fix for the censoring asymmetry,** by weighting or by an explicit limitation, and a way to handle patients who appear in both arms.
- **Replication in independent data.**

**Could the design have shown it?** No. The interval half-width is about 9.6 kg, so an effect would need to be about 10 kg to separate from zero and about 14 kg to be detected reliably (80% power). A realistic metformin effect on weight is a few kilograms, so even a true effect would very probably have been missed. The null result is absence of evidence, not evidence of absence. Four things limited the precision: the population definition (150 of 203 initiators removed), missing outcomes (about 70% of the rest), weight noise of about 14 kg between weighings, and a model with 12 columns fitted on 96 patients.

What the design did well does not depend on the data: the protocol was committed before any outcome was computed, every patient's clock starts at their own index date, covariates come only from before it, the pre-specified model is kept apart from the one added afterwards, and the controls ran through the same pipeline. These make the null result honest. They do not make it informative.

# Part II: the data and regulatory package

## 7. Governance

### 7.1 The controller

On real records the data would come from four providers: PAGNI University Hospital, Venizeleio General Hospital, Chania General Hospital and Rethymno Health Centre, each the controller of its own records (GDPR Articles 4(7) and 24). For this study the controller is **PAGNI University Hospital** in Heraklion: it determines the purpose and means, hosts the analysis and answers to the Hellenic Data Protection Authority. The other three providers send their extracts under a data sharing agreement and approve the use of their own records. If the four set the purpose together they would instead be joint controllers under Article 26. The people who sign are the principal investigator, **John Doe (fictional name)**, Consultant Endocrinologist at PAGNI, who signs the application and answers for the study; PAGNI's data protection officer, consulted before the application (Articles 38 and 39); the data custodian, PAGNI's health informatics service, who prepares the extract and confirms deletion at the end; and the three of us as researchers under the PI. On the synthetic Lab 1 cohort no controller is needed, because the data are generated and are not personal data. We name the roles because the brief asks who would carry them.

### 7.2 The basis

On real data this is scientific research in the sense of GDPR Article 89: estimating the effect of a routine treatment for future patients, not treating the patients in the data. Lawfulness rests on Article 6(1)(e), a task in the public interest, because PAGNI is a public university hospital whose tasks include research. For health data the condition is **Article 9(2)(j)**, processing necessary for scientific research, based on Member State law and subject to the safeguards of Article 89(1), here **Article 30 of Greek Law 4624/2019**. Consent is not used: asking thousands of former patients is impracticable, and those who could not be reached would be missing in a way that biases the result. The Article 89 safeguards are: (1) the question, population and analysis were fixed and committed before any outcome was computed, and every later change is logged; (2) minimisation to the columns in 7.4; (3) pseudonymisation with a study-specific pseudonym, the key staying with the custodian; (4) analysis only inside the controller's trusted research environment; (5) only checked aggregate outputs leave; (6) no decision is taken about any individual patient on the basis of the study; (7) the extract is destroyed at the end. On synthetic data no basis is needed, because no real person is in the file.

### 7.3 The access route

Two separate bodies decide. The **research ethics committee** of PAGNI decides whether the study is ethical and scientifically sound and whether processing without consent is justified. The **data access committee** decides whether this data may be released in this form, scoring the request against the Five Safes. It should include an independent chair, information governance, a clinician, a statistician, the data custodian, a lay member and a secretary who keeps the record. Before both, the controller completes a data protection impact assessment (Article 35). The committees see `protocol.md`, `phenotypes/` with the code list, the analysis plan, the impact assessment and this governance section. Our own Five Safes score, using the rubric in `lectures/week10/request.py`, is **14 out of 15**: People 3, Projects 3, Settings 3, Data 2 and Outputs 3. The one criterion not met is D3 (dates coarsened), because the design needs exact intervals. No safe scores below 2, so the rubric's rule is to approve. We expect these conditions: analysis only in the trusted research environment, no download, every output checked before release, material protocol changes going back to the ethics committee, and destruction of the extract at the end. On synthetic data no committee reviewed the study. We worked on laptops and in a GitHub repository, which is acceptable only because the data are synthetic.

### 7.4 The data

Only the columns the protocol uses would be requested: pseudonym, year of birth, sex and date of death (patients); encounter date and class; condition codes and start dates; medication codes, start dates, dispenses and reason codes; and observation codes, dates and values for weight, blood pressure and smoking only. Not requested, although the files contain them, are name, national identifiers, passport and licence numbers, address, postcode, coordinates, income, healthcare costs, payer, and cholesterol and HDL values. Dates are not coarsened, because the design needs exact intervals. Instead the custodian shifts all of a patient's dates by the same random offset, which keeps every interval the study uses. We asked for and did not get **HbA1c**, the main reason a doctor starts metformin, so its absence is the largest unmeasured confounder in the study; **height**, so there is no BMI; and **dispensing records** showing who kept taking the drug, so there is no per-protocol analysis. On synthetic data we used all five files as given, including fake names and addresses, because nobody can be identified.

### 7.5 The outputs

Only aggregate results leave the trusted research environment, and each is checked by an output checker who is not on the project. No published cell counts fewer than **10** patients. Where a suppressed cell could be recovered by subtraction from a total, a second cell is suppressed as well (complementary suppression). Effect estimates are released only with the number of patients they are based on, and only if both arms have at least 10. A cumulative register records every release and checks each new output against it, so that two approved outputs cannot be subtracted to isolate a patient. Our cumulative release is: the flow diagram, Table 1, the missing outcome counts, the naive and adjusted estimates, the control results, the sensitivity table and the immortal-time comparison. Several of these are counts of the same population cut in different ways, which is where the differencing attack works, so the flow diagram and Table 1 are the most likely to need complementary suppression. By our own rule, several rows of our sensitivity table, with 5, 6 and 7 initiators, and the otitis media control would not be releasable on real data. On synthetic data our tables go into `outputs/` without checking.

### 7.6 The end

On real data the extract is kept in the trusted research environment until the report is accepted, plus the verification period the ethics committee sets, and is then **deleted**. The data custodian confirms the deletion in writing to the controller, and the confirmation is filed in the register. What survives is the code, the protocol, the amendment log and the approved aggregate outputs, so that anyone granted the same access can reproduce any number. The data do not survive. Individual notice to patients would be disproportionate, so under **Article 14(5)(b)** the controller publishes a notice describing the study, its basis and how to object. On synthetic data nothing needs deleting: the repository keeps everything, including the data, because they are synthetic and part of the course repository.

## 8. Dataset description and quality label

### 8.1 Article 77 description

Article 77(1) asks the data holder to describe the source, scope, main characteristics and nature of the data and the conditions under which it is made available. This describes the **analysis dataset** produced by `dataset.py`, not the whole Lab 1 cohort.

| Field | Value |
|---|---|
| Title | HY-489 Track 3 analysis dataset: metformin initiation and body weight |
| **Source** | **Synthetic.** Derived from the HY-489 Lab 1 cohort, which was generated by Synthea. No real person is in it. |
| How it was made | `dataset.py`, from the five Lab 1 CSVs, following `protocol.md` v1 and `phenotypes/`. Rerunning it from a fresh clone reproduces the file exactly. |
| Scope | Adults with type 2 diabetes or prediabetes: new users of metformin and eligible non-users, each with their own index date |
| Main analysis | 360 rows: 36 initiators and 324 non-initiators (population P1); 329 distinct patients, because 31 appear as non-initiators first and initiators later |
| Whole file | 1,609 rows: metformin and the amoxicillin negative control exposure, each under populations P1 and P2 |
| Temporal coverage | Index dates 1948 to 2026; end of data 2026-09-25 |
| Spatial coverage | Crete, six postcode areas, as the source cohort |
| Nature | Article 51 category (a), electronic health records: diagnoses, prescriptions, encounters, vital signs |
| Content | 39 columns: arm, index date, covariates measured on or before index (two definitions each), censoring date and reason, outcomes O1, O2 and O1-short, three negative control outcomes |
| Coding | SNOMED CT for conditions, RxNorm for medications, LOINC for observations. The source files declare SNOMED and do not declare RxNorm or LOINC. |
| Personal data | None. Identifiers are the generator's random UUIDs. |
| Conditions of availability | Inside the course repository, for teaching. No access route, fee or opt-out applies, because it is not a real dataset. |

The line that matters is **Source**, which says *synthetic* in a field of its own and not in a footnote. A catalogue is read by software before it is read by a person, so any copy of this description has to keep that line.

### 8.2 Article 78 quality and utility label

Article 78(3) has six element groups, and only one can be measured in full from the files: (a) data documentation (partly: format, standards and source above); (b) technical quality (in full, below); (c) quality management (an organisational fact; for us, the protocol was committed before outcomes, amendments are logged and code is reviewed through pull requests); (d) coverage (partly: representativity needs a population denominator the files do not have); (e) access information (no permit process has run); (f) data modifications (partly: every step from source to analysis file is in `dataset.py` and the git history).

**Technical quality (b), computed by `r2_label.py` (`outputs/r2_label.md`).** Each dimension scores as its worst check. Grades: A ≥ 95, B ≥ 85, C ≥ 70, D ≥ 50, E below.

| Dimension | Worst check | Worst | Grade | Mean | Grade |
|---|---|---|---|---|---|
| Completeness | weight near one year (O2), everyone | 15.8% | E | 43.9% | E |
| Correctness | (all checks pass) | 100% | A | 100% | A |
| Concordance | metformin's reason (T2D) on the problem list by the first prescription | 12.8% | E | 35.0% | E |
| Plausibility | adult weights within two years agree to 10 kg | 37.6% | E | 75.6% | C |
| Currency | index date within 5 years of the end of data | 8.3% | E | 52.2% | D |
| **Label** | | | **E** | | E |

**What the label says about our question.** The dimensions that matter for it are completeness and plausibility of the outcome, and both fail, for different reasons.

- **Completeness of the outcome.** A weight is recorded only when the patient is seen. Every eligible patient has a baseline weight by construction, but only 11 of 36 initiators (30.6%) and 85 of 324 non-initiators (26.2%) have one in the O1 window, and only 15.8% have one near one year. The share missing is similar in the two arms, which is the best case, but it does not show who is missing: if the patients who come back are the ones whose weight changed, complete-case analysis is biased in a direction we cannot see. Table 1 is therefore reported a second time for complete cases only.
- **Plausibility of the outcome.** Each value on its own looks fine: 99.9% of raw weights lie between 30 and 250 kg, and the 14 that do not are excluded by the rule in `phenotypes/outcome_weight.md`. The problem is between values. Across the whole cohort, two weights of the same adult at most two years apart differ by a median of **14.1 kg**, and by more than 30 kg in about 15% of 2,143 pairs. In the main analysis, 16 of the 96 patients with an O1 weight have a change larger than 30 kg. A drug effect of a few kilograms would be very hard to see under this noise with 11 treated patients.
- **Plausibility of the exposure.** 87 of 203 metformin initiators (43%) were under 18 at their first prescription, and 53 were under 10. The adult restriction in the protocol removes them, but a researcher reading the catalogue should know before applying.
- **Concordance.** Every metformin prescription gives type 2 diabetes as its reason, yet only 12.8% of initiators have it on their problem list by the first prescription. That is why population P1 leaves 36 of 203 initiators, and why P2 exists.
- **Correctness is A and tells the reader almost nothing.** The dimensions that score well are the ones a data holder can fix alone with a schema. The ones that score E decide whether this study can answer its question, and under Article 78 a researcher would see them before applying and not in month nine of the project.

The label describes these files and nothing else. A grade E on plausibility here is evidence about the generator, not about the clinical practice of the four providers named in 7.1.

### 8.3 The permit paragraph

On real data PAGNI University Hospital (the controller, 7.1) would apply to the Greek health data access body for a **data permit** under Article 68, through an application under Article 67, with the principal investigator named in 7.1 as the responsible person. The purpose is **Article 53(1)(e)**: scientific research related to the health sector that contributes to public health and to the quality and safety of care, here whether a routinely prescribed drug has the effect on body weight that clinicians assume. Points (a) to (c) are reserved for public sector bodies acting on their legal tasks (Article 53(2)), and this is research and not a public health task, even though PAGNI is a public hospital. It is not a prohibited use under Article 54: there is no decision about any individual patient, no use by insurers or employers, and no advertising, and the result is an aggregate estimate published whatever it shows.

The application (Article 67) names the applicant and the three researchers working under the PI; states the purpose and the expected public benefit; lists the data requested, which is exactly 7.4, from all four providers for the whole record history; asks for data that are **pseudonymised, not anonymised**, because the design needs exact intervals between prescription and weight and must link four tables per patient; brings in no external dataset; sets out the safeguards of 7.2; gives a processing period to the end of the study plus three months; and attaches the ethics committee decision (7.3). The data would be processed only inside the secure processing environment of the health data access body (Article 73), with no record-level download, and only aggregate tables would leave after the output check in 7.5.

The body has three months from a complete application to decide, extendable by three (Article 68(4)). The data holders then have three months to supply the data (Article 60), and the body two more to make it available (Article 68(7)). In the Week 11 simulation that is a median of about six months from application to data. Patients who opted out (Article 71) are not in the extract, and we would report how many, because if opting out is related to age or illness it changes who our population is. Before applying we would read the Article 78 label of each provider's dataset: a completeness or plausibility grade like ours on body weight would be grounds to change the outcome before spending six months on a permit. On synthetic data no permit was needed and none was sought, because the data are not personal data and the course rules forbid submitting a real application as a class exercise. We wrote the paragraph because the brief asks what the route would be.

## 9. Regulatory classification

### 9.1 Classification

**The study is not a medical device.** Under MDR Article 2(1), software is a device only if its manufacturer intends it for a specific medical purpose in human beings. Our code estimates an association in a synthetic cohort, informs no decision about any individual patient, and is not placed on the market or put into service for care. Rule 11, which classifies software that is already a device, is therefore never reached. Under the AI Act it is not a product covered by Annex I and not an Annex III use case, so Article 6 does not make it high-risk. It is also a fixed statistical procedure run once, not a system deployed to generate outputs for new inputs, and Article 2(6) excludes systems developed and put into service solely for scientific research and development.

**A hypothetical prescribing rule would be a device.** If the clinical team turned our result into a rule in their EHR, the software would provide information used for a therapeutic decision. Under MDR Annex VIII Rule 11 that is class IIa by default, class IIb if the decisions may cause a serious deterioration of health, and class III if they may cause death or irreversible deterioration. Our reading is class IIa as the starting point, moving towards IIb if the rule could recommend metformin without checking contraindications such as severe kidney impairment. The classification follows the intended purpose, not the label. A hospital building it for its own use could rely on the in-house manufacture exemption in Article 5(5), under conditions. (with AI assistance)

**The AI Act depends on how the rule is built.** A fixed if-then rule written by people from our finding is not an AI system (Article 3(1), recital 12), so only the MDR applies. A model trained on the hospital's EHR data that predicts each patient's weight change infers outputs from its inputs and is an AI system. As a device in class IIa or above it needs a notified body, so it is a product covered by Annex I legislation that requires third-party conformity assessment, and Article 6(1) makes it **high-risk**. A regression with fitted coefficients sits near the edge of the definition, and for planning we treat it as in scope.

### 9.2 Intended purpose

**Of the study:** to estimate the association between starting metformin and weight change in a synthetic cohort, for a university course. The output is a table of estimates and intervals in this report.

**Of the hypothetical function,** as the hospital would have to write it: *software integrated in the hospital EHR that, for an adult with type 2 diabetes or prediabetes, shows the expected change in body weight on metformin and recommends for or against starting it on that basis, to support the prescriber's decision.*

Our result could not support that purpose: the estimate is inconclusive (−7.0 kg, 95% CI −16.7 to +2.4), the design could only detect effects above about 10 kg, the controls were uninformative, weight is not the clinical reason for prescribing metformin, and the data are synthetic. The correct regulatory outcome of this study is to report an estimate with its limits, not to deploy a rule.

### 9.3 Annex IV elements

The elements a script can produce, and what a real rule would still need:

| Annex IV element | What our scripts and files produce | What a real rule would still need |
|---|---|---|
| General description and intended purpose | The purpose statements in section 9.2; `README.md`. | The users (prescribers), the EHR interfaces, versions and instructions for use. |
| Development process and design choices | `protocol.md` (committed 20 November, before any outcome), `amendments.md`, the git history. | A design specification, the rationale for key choices, and the assumptions made, for example no unmeasured confounding. |
| Data and data governance | `phenotypes/` with `codes.csv`, `outputs/flow.md`, `table1.md`, `missingness.md`, the 30 to 250 kg weight filter. | Real data provenance, representativeness for the target patients, examination of bias, labelling procedures. |
| Validation, testing and metrics | The controls, the sensitivity grid and bootstrap intervals in `outputs/results.csv`; the metric is the interval width, about 19 kg. | External validation, performance metrics for individual predictions, signed and dated test reports. |
| Performance limits and foreseeable risks | Section 6: only effects above about 10 kg detectable; 69% to 74% missing outcomes; noisy weights. | Performance by subgroup, foreseeable misuse (for example in children) and contraindications. |
| Human oversight | Cross-review of every change by pull request. | The prescriber decides, can override, and sees why the rule fired. |
| Risk management, changes and monitoring | The git history records every change. | A risk management system across the lifecycle, monitoring of prescribing outcomes and drift, an update procedure, cybersecurity measures and the declaration of conformity. |

## 10. A real data access policy

### Whose policy, and why this one

We appraise the access regime of **Findata**, the Finnish Social and Health Data Permit Authority. It grants permits for the secondary use of social and health register data under the Act on the Secondary Use of Health and Social Data (552/2019), in particular when data from several controllers are combined ([Suomi.fi service description](https://www.suomi.fi/services/data-permit-for-secondary-use-social-and-health-register-data-the-national-institute-for-health-and-welfare-thl/b71ed78b-d3ab-4ae8-b49d-2831701a81bb)). It is the closest existing thing to an EHDS health data access body, and the same situation as our study: records from several providers, combined for research, under a permit instead of consent.

We apply Week 10's ranking of controls (slide 7.1) row by row, asking three things: does the policy **have** the control (it is built in and enforced), does it only **assert** it (it is a rule or a promise that relies on someone's behaviour), and does the control need **continuous attention** to keep working.

### Week 10's ranking applied

| Control (Week 10 rank) | Findata | Has / asserts | Needs continuous attention? |
|---|---|---|---|
| **Not collecting the column** (total) | Every application needs a data utilisation plan, and the authority defines the sample and the data to be extracted ([Findata presentation](https://www.ehalsomyndigheten.se/globalassets/ehm/3_om-oss/sa-jobbar-vi-med-e-halsa/finland_findata.pdf)). | **Asserts.** Minimisation depends on the applicant's plan and the case handler's judgement. Nothing technical stops a broad request that is well argued. | Yes: every decision. |
| **Trusted research environment** (high) | Data are processed in an audited secure environment. The default is Findata's own environment, **Kapseli**, built by CSC on the ePouta private cloud and audited by an external auditor ([Vilpponen et al.](https://arxiv.org/pdf/2412.06800)). Individual-level data are not released to researchers ([University of Helsinki guide](https://www.helsinki.fi/en/helsinki-institute-social-sciences-and-humanities/research-data-guide-register-data)). | **Has.** The permanent copy on a researcher's laptop, the failure Week 10 calls irreversible, is designed out. | Partly: the audit must be repeated, and exceptions must be justified. Another audited environment needs a stated reason ([Aalto](https://www.aalto.fi/en/services/secure-operating-environment-for-health-and-social-data)), and a 2026 amendment allows permits, for a specific reason, to environments other than audited ones ([University of Eastern Finland](https://www.uef.fi/en/library/act-on-the-secondary-use-of-health-and-social-data)). Each exception weakens the strongest control. |
| **Cumulative output register** (high) | We found no published statement that Findata keeps a register of a project's past outputs and checks new requests against it. | **Absent, as far as we can tell.** This is the only defence against the differencing attack that Week 10 demonstrated. | Would need it: a register only works if every release is entered and consulted. |
| **Output checking, rules-based** (medium) | Findata "controls anonymity of results" before they leave Kapseli ([Findata presentation](https://www.ehalsomyndigheten.se/globalassets/ehm/3_om-oss/sa-jobbar-vi-med-e-halsa/finland_findata.pdf)). | **Has**, with the Week 10 caveat: rules catch small cells but miss dominance and differencing. The researcher still carries responsibility for what is published. | Yes: every export, by a person. |
| **Data access committee** (medium) | Findata decides permits as a public authority, with a promised processing time of up to three months ([University of Eastern Finland](https://www.uef.fi/en/kirjasto/toisiolaki)). | **Has.** Good at refusing bad projects. | It is blind after approval, as Week 10 says, unless the conditions of the permit are monitored. |
| **Audit logging with review** (low to medium) | Kapseli is an audited, access-controlled environment. We found no public statement of who reads the access logs or how often. | **Asserts** at best. | Yes: Week 10's arithmetic says a log nobody reads protects no one. |
| **Training and attestation** (low) | Users of the related Statistics Finland environment sign a pledge of secrecy, and a breach can shut down the connection for the researcher or the whole organisation ([Statistics Finland rules](https://stat.fi/static/media/uploads/tup_en/mikroaineistot/tilastokeskuksen_tutkijapalveluiden_saannot_en.pdf)). | **Asserts.** Necessary, and Week 10's point stands: almost every inappropriate access was by trained staff. | Low effort, low value. |
| **End of the project** | Findata "removes the data after the permit expires" ([Findata presentation](https://www.ehalsomyndigheten.se/globalassets/ehm/3_om-oss/sa-jobbar-vi-med-e-halsa/finland_findata.pdf)). | **Has**, because the data never left Kapseli. | Low: it follows from the environment. |

### What this means

**What it has.** The two highest-value controls that can be built: the data stay inside an audited environment, and nothing leaves without an output check. This is what our own R1 asks for in 7.3 to 7.6, and it is why a study like ours could get a permit: exact dates are acceptable because the setting is strong (Week 10, slide 2.8).

**What it only asserts.** Minimisation and log review. Both depend on people doing the right thing for each project, and neither is visible from outside. The top row of Week 10's ranking, not collecting the column, is the one most dependent on judgement.

**What is missing.** A cumulative output register. Week 10 calls it the only defence against differencing, and Findata's public material does not mention one. Our own R1 includes one (7.5).

**What needs continuous attention.** Output checking (every export), the permit decision (every application), and the exceptions to the secure environment that the 2026 amendment makes easier. The strongest control in the regime is also the one now being loosened.

**Comparison with our study.** Our R1 relies on the same two strong controls (a controller-operated environment and output checking) and adds a cumulative register. As we actually worked, on synthetic data in a public GitHub repository, we had none of them, which is acceptable only because no real person is in the data.

### Sources (accessed 13 December 2026)

- Suomi.fi, *Data permit for secondary use of social and health register data*.
- University of Eastern Finland library, *Act on the Secondary Use of Health and Social Data* (two pages).
- Vilpponen H. et al., *Secondary Use of Health Data: Centralized Structure and Information Security Frameworks in Finland*, arXiv:2412.06800.
- Findata, presentation to the Swedish eHealth Agency (*finland_findata.pdf*).
- Aalto University, *Secure operating environment for health and social data*.
- University of Helsinki, *Research Data Guide: Register Data*.
- Statistics Finland, *Rules and instructions of Research Services*.

## References

- Hernán MA, Robins JM. Using big data to emulate a target trial when a randomized trial is not available. *American Journal of Epidemiology* 2016;183(8):758–764.
- Lipsitch M, Tchetgen Tchetgen E, Cohen T. Negative controls: a tool for detecting confounding and bias in observational studies. *Epidemiology* 2010;21(3):383–388.
- Suissa S. Immortal time bias in pharmacoepidemiology. *American Journal of Epidemiology* 2008;167(4):492–499.
- Regulation (EU) 2017/745 on medical devices (MDR), Article 2, Article 5(5) and Annex VIII, Rule 11.
- Regulation (EU) 2024/1689 laying down harmonised rules on artificial intelligence (AI Act), Articles 2, 3 and 6, recital 12 and Annex IV.
- Regulation (EU) 2016/679 (GDPR), Articles 6, 9 and 89, and Greek Law 4624/2019, Article 30.
- Regulation (EU) 2025/327 on the European Health Data Space, Articles 53, 77 and 78.
- Course material: Week 9 lecture and `lectures/week09/` (`cohort.py`, `study.py`); Weeks 10 to 12 lectures.
- Findata and the other sources for section 10 are listed at the end of that section.