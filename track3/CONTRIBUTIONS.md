# Contributions

| Member | Work package | What they did |
|---|---|---|
| Nikiforos Chairetis | WP1 · protocol and phenotypes, R1 | Target trial protocol (`protocol.md`, committed 20 November 2026, 19:08, before any outcome); phenotypes with two definitions each and their codes (`phenotypes/`); choice and justification of the controls; amendment log (`amendments.md`); R1 governance; draft of R4 (Findata); WP1 report section (`report_wp1.md`); README; comparison with the data generator; review and merge of the dataset update (PR #5) and the R3 section. |
| Myron Giakoumakis | WP2 · analysis dataset, R2 | Repository and project skeleton, feasibility counts and first plan (PR #1); `dataset.py` and the analysis dataset (new-user design, index dates for both arms, baseline-only covariates, outcome O1/O2); Table 1, flow diagram and missingness outputs (`outputs/`); same-day weight rule and columns for the immortal-time demonstration; R2 (Article 77 description, Article 78 quality and utility label, Article 53 permit paragraph); WP2 report section (`report_wp2.md`). |
| Michalis | WP3 · estimate and controls, R3 | `analysis.py` (naive, adjusted, stratified, patient-level bootstrap, controls, sensitivity grid, immortal-time demonstration); the results and sensitivity analysis; R3 classification; interpretation of the results; review and merge of the dataset (PR #3); assembly of `REPORT.md`. |
| all | R4, report, slides | |

**Git usernames:** `reths` = Nikiforos Chairetis (merges made in the GitHub web interface also appear as "Nikiforos Chairetis") · `myrongiak` = Myron Giakoumakis · `MichailChachlioutakis` = Michalis.

## Tools used

- **Nikiforos:** Claude (Anthropic), an AI assistant, to draft the protocol, the phenotype files, the control justifications, the amendments, R1, R4, the README and the WP1 report section, to check the feasibility counts, to review the analysis code against the protocol, and to read the data generator. Every part was reviewed, edited where needed and committed by me, and I can explain it.
- **Myron:** Claude Pro (Anthropic), an AI assistant, to fully understand the project, to break it down into parts so I understood exactly what was asked of us, and then, step by step and working together with it, to write the code. Every part was reviewed, edited where needed and committed by me, and I can explain it.
- **Michalis:** Claude (Anthropic), an AI assistant, to help plan and write `analysis.py`, to interpret the results, to draft R3 and the interpretation and to assemble the report. Every part was reviewed, edited where needed and committed by me, and I can explain it.

## Signed

- Nikiforos Chairetis (csd5077): signed, 13 December 2026
- Myron Giakoumakis (csdp1488): signed, 13 December 2026
- Michail Chachlioutakis (csd4818): signed, 13 December 2026
