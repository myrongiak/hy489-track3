# HY-489 · Track 3 · Metformin initiation and body weight

An observational study, planned as a target trial and committed before any outcome was computed: does starting metformin change body weight, compared with similar patients who did not start it, in the synthetic Lab 1 cohort?

**Repository:** https://github.com/myrongiak/hy489-track3 (Group B: Nikiforos Chairetis, Myron Giakoumakis, Michail Chachlioutakis)

**Where things are.** This repository is a fork of the course repository. The whole project lives in this folder, `track3/`; the data is the course's single copy in `../labs/lab01/data/`, read by relative path. The git history, which dates the protocol commit, is at the repository root (`../.git`). Run `check_project.py` on this folder.

## Reproduce

Python 3, standard library only, nothing to install. From a fresh clone of this repository:

```
cd track3
python3 feasibility.py      # counts used to choose the question (no outcome values)
python3 dataset.py          # analysis dataset, Table 1, flow, missingness   -> outputs/
python3 analysis.py         # estimates, controls, sensitivity, immortal time -> outputs/results.csv, outputs/immortal_time.csv
python3 r2_label.py         # R2: Article 77 description and Article 78 label -> outputs/r2_label.md
```

Run them in this order: `analysis.py` and `r2_label.py` read `outputs/analysis_dataset.csv`, which `dataset.py` writes. The four scripts take about 1.5 minutes in total on a laptop, most of it the 2,000 bootstrap resamples in `analysis.py` (fixed seed, so the numbers are identical on every run).

Every number in the report is in a file in `outputs/`.

## Files

| File | What |
|---|---|
| `PLAN.md` | the one-page plan submitted on 20 November, unchanged |
| `protocol.md` | target trial protocol, committed 20 November 2026, 19:08, before any outcome |
| `amendments.md` | every change to the protocol after that commit, with date and reason |
| `phenotypes/` | computable phenotypes, each defined at least two ways, codes in `codes.csv` |
| `feasibility.py` | counts used to choose the question |
| `dataset.py` | WP2: study population, index dates, covariates, outcomes |
| `analysis.py` | WP3: naive and adjusted estimates, controls, sensitivity, immortal-time demonstration |
| `r2_label.py` | R2: computed dataset description and quality label |
| `outputs/` | every table and figure in the report, as written by the code |
| `R1_governance.md` | R1 governance (report section 7) |
| `R2_description_label_permit.md` | R2 description, label and permit (report section 8) |
| `R3_Classification.md` | R3 classification (report section 9) |
| `R4_real_policy.md` | R4 a real data access policy (report section 10) |
| `REPORT.md` | the report, from `REPORT_TEMPLATE.md` |
| `CONTRIBUTIONS.md` | who did what, tools used (including AI assistants), signed |
| `slides.pdf` | the presentation |
