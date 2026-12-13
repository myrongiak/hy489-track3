# Report section draft · WP1, the protocol and the phenotypes

Owner: Nikiforos. To be pasted into `REPORT.md` under The question, Method and Governance. Where a part was drafted with an AI assistant (Claude), it is marked "(with AI assistance)"; every such part was reviewed, changed where needed and committed by me, and is declared in `CONTRIBUTIONS.md`.

## Choosing the question

The group chose **metformin initiation → change in body weight** from the brief's candidate questions. Myron's `feasibility.py` counted, without reading any outcome value, how many new users of each drug had a measurement before and after starting. Statin → cholesterol had only 14–38 such patients because cholesterol is measured about once every 6.5 years; antihypertensive → emergency visits had only 10 events. Metformin → weight had 68–132, because weight is recorded at every visit. I checked these counts independently before agreeing (with AI assistance).

## The protocol

`protocol.md` is a target trial table: eligibility, treatment strategies, assignment, outcome, follow-up start and end, causal contrast (intention-to-treat analogue) and a ten-step analysis plan. For each row it states the trial we would run and how we emulate it in the cohort. It was **committed on 20 November 2026 at 19:08, before any outcome was computed**; the git history is the proof. A final section lists what was looked at before the commit: counts and codes only, no weight values (with AI assistance).

## Phenotypes

Every concept is defined at least two ways in `phenotypes/`, with the codes taken from the cohort files themselves and collected in `codes.csv` (with AI assistance):

- **Exposure:** E1 first-ever metformin prescription; E2 the same with at least two dispenses.
- **Outcome:** O1 first weight in [+90, +730] days minus the last baseline weight; O2 the weight nearest one year minus the mean baseline weight.
- **Population:** P1 type 2 diabetes or prediabetes on the problem list; P2 also a prescription whose reason is type 2 diabetes. P2 adds patients to the initiator arm only, which is why P1 is primary.
- **Covariates:** hypertension, obesity, hyperlipidaemia and smoking each have two definitions (diagnosis, or diagnosis or a proxy); age, sex, baseline weight, year and visits are measured directly. Pregnancy is used for exclusion and censoring.

## Controls

Chosen and justified in the protocol before any outcome (with AI assistance):

- **Negative control outcomes:** new acute pharyngitis, chronic sinusitis and otitis media. Metformin cannot affect them, and like weight they are recorded only when a patient is seen, so they also test detection bias. Three, because Week 9 asks for three.
- **Negative control exposure:** starting amoxicillin, which should not change weight.
- **Positive control:** a known effect injected into the initiators' outcome (−2 kg and −5 kg). The antihypertensive → blood pressure control was dropped because `study.py` shows no such effect in this cohort once age is taken into account.

## Amendments

Two changes were made after the protocol commit and before any outcome was computed, each logged in `amendments.md` with date and reason: the positive control was aligned with the plan (20 November), and two negative control outcomes were added (24 November). During the analysis three further deviations appeared: an additional five-covariate model chosen after Table 1, the immortal-time demonstration run on mortality instead of weight, and the finding that E2 uses dispensing information recorded after the index date. They are reported in section 5 and in `amendments.md`.

## Governance (R1) and the real policy (R4)

R1 follows the six paragraphs of Week 10 (with AI assistance). The records come from four providers; PAGNI University Hospital is named as controller, with the others under data sharing agreements, and the principal investigator is a fictional consultant endocrinologist ("John Doe"). The basis is GDPR Article 6(1)(e) and 9(2)(j) with Article 89 safeguards and Article 30 of Greek Law 4624/2019. Approval goes through an ethics committee and a data access committee; our own Five Safes score is 14/15. The hardest decision was dates: the design needs exact intervals, which costs a point on safe data, offset by analysis only inside the controller's environment.

For R4, shared by the group, I drafted the appraisal of Findata's access regime against Week 10's ranking of controls (with AI assistance).

## Review

I reviewed and approved the other packages' pull requests against the protocol. In the analysis I flagged that the positive control was first run on the wrong dataset, which Michalis corrected (with AI assistance). I merged the dataset update (PR #5) and the R3 section.

## Comparison with the generator

After the results were final, I read `labs/lab01/gen_dataset.py` (with AI assistance). Every body weight is drawn independently at each encounter as Normal(74, 15), with no link to metformin, age or the previous weight, so **the true effect is zero**. Prescriptions are assigned at random, regardless of age or diagnosis, which explains why 150 of 203 metformin users have no diabetes diagnosis and 87 were children. The main estimate, −7.0 kg (95% CI −16.7 to +2.4), includes zero: the design did not produce a false finding, but with an interval about 19 kg wide it could not have detected a realistic effect either.
