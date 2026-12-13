# R4 · A real data access policy: Findata (Finland)

13 December 2026. To be placed as section 10 of `REPORT.md`.

## Whose policy, and why this one

We appraise the access regime of **Findata**, the Finnish Social and Health Data Permit Authority. It grants permits for the secondary use of social and health register data under the Act on the Secondary Use of Health and Social Data (552/2019), in particular when data from several controllers are combined ([Suomi.fi service description](https://www.suomi.fi/services/data-permit-for-secondary-use-social-and-health-register-data-the-national-institute-for-health-and-welfare-thl/b71ed78b-d3ab-4ae8-b49d-2831701a81bb)). It is the closest existing thing to an EHDS health data access body, and the same situation as our study: records from several providers, combined for research, under a permit instead of consent.

We apply Week 10's ranking of controls (slide 7.1) row by row, asking three things: does the policy **have** the control (it is built in and enforced), does it only **assert** it (it is a rule or a promise that relies on someone's behaviour), and does the control need **continuous attention** to keep working.

## Week 10's ranking applied

| Control (Week 10 rank) | Findata | Has / asserts | Needs continuous attention? |
|---|---|---|---|
| **Not collecting the column** (total) | Every application needs a data utilisation plan, and the authority defines the sample and the data to be extracted ([Findata presentation](https://www.ehalsomyndigheten.se/globalassets/ehm/3_om-oss/sa-jobbar-vi-med-e-halsa/finland_findata.pdf)). | **Asserts.** Minimisation depends on the applicant's plan and the case handler's judgement. Nothing technical stops a broad request that is well argued. | Yes: every decision. |
| **Trusted research environment** (high) | Data are processed in an audited secure environment. The default is Findata's own environment, **Kapseli**, built by CSC on the ePouta private cloud and audited by an external auditor ([Vilpponen et al.](https://arxiv.org/pdf/2412.06800)). Individual-level data are not released to researchers ([University of Helsinki guide](https://www.helsinki.fi/en/helsinki-institute-social-sciences-and-humanities/research-data-guide-register-data)). | **Has.** The permanent copy on a researcher's laptop, the failure Week 10 calls irreversible, is designed out. | Partly: the audit must be repeated, and exceptions must be justified. Another audited environment needs a stated reason ([Aalto](https://www.aalto.fi/en/services/secure-operating-environment-for-health-and-social-data)), and a 2026 amendment allows permits, for a specific reason, to environments other than audited ones ([University of Eastern Finland](https://www.uef.fi/en/library/act-on-the-secondary-use-of-health-and-social-data)). Each exception weakens the strongest control. |
| **Cumulative output register** (high) | We found no published statement that Findata keeps a register of a project's past outputs and checks new requests against it. | **Absent, as far as we can tell.** This is the only defence against the differencing attack that Week 10 demonstrated. | Would need it: a register only works if every release is entered and consulted. |
| **Output checking, rules-based** (medium) | Findata "controls anonymity of results" before they leave Kapseli ([Findata presentation](https://www.ehalsomyndigheten.se/globalassets/ehm/3_om-oss/sa-jobbar-vi-med-e-halsa/finland_findata.pdf)). | **Has**, with the Week 10 caveat: rules catch small cells but miss dominance and differencing. The researcher still carries responsibility for what is published. | Yes: every export, by a person. |
| **Data access committee** (medium) | Findata decides permits as a public authority, with a promised processing time of up to three months ([University of Eastern Finland](https://www.uef.fi/en/kirjasto/toisiolaki)). | **Has.** Good at refusing bad projects. | It is blind after approval, as Week 10 says, unless the conditions of the permit are monitored. |
| **Audit logging with review** (low–medium) | Kapseli is an audited, access-controlled environment. We found no public statement of who reads the access logs or how often. | **Asserts** at best. | Yes: Week 10's arithmetic says a log nobody reads protects no one. |
| **Training and attestation** (low) | Users of the related Statistics Finland environment sign a pledge of secrecy, and a breach can shut down the connection for the researcher or the whole organisation ([Statistics Finland rules](https://stat.fi/static/media/uploads/tup_en/mikroaineistot/tilastokeskuksen_tutkijapalveluiden_saannot_en.pdf)). | **Asserts.** Necessary, and Week 10's point stands: almost every inappropriate access was by trained staff. | Low effort, low value. |
| **End of the project** | Findata "removes the data after the permit expires" ([Findata presentation](https://www.ehalsomyndigheten.se/globalassets/ehm/3_om-oss/sa-jobbar-vi-med-e-halsa/finland_findata.pdf)). | **Has**, because the data never left Kapseli. | Low: it follows from the environment. |

## What this means

**What it has.** The two highest-value controls that can be built: the data stay inside an audited environment, and nothing leaves without an output check. This is what our own R1 asks for in paragraphs 7.3 to 7.6, and it is why a study like ours could get a permit: exact dates are acceptable because the setting is strong (Week 10, slide 2.8).

**What it only asserts.** Minimisation and log review. Both depend on people doing the right thing for each project, and neither is visible from outside. The top row of Week 10's ranking, not collecting the column, is the one most dependent on judgement.

**What is missing.** A cumulative output register. Week 10 calls it the only defence against differencing, and Findata's public material does not mention one. Our own R1 includes one (paragraph 7.5).

**What needs continuous attention.** Output checking (every export), the permit decision (every application), and the exceptions to the secure environment that the 2026 amendment makes easier. The strongest control in the regime is also the one now being loosened.

**Comparison with our study.** Our R1 relies on the same two strong controls (a controller-operated environment and output checking) and adds a cumulative register. As we actually worked, on synthetic data in a public GitHub repository, we had none of them, which is acceptable only because no real person is in the data.

## Sources (accessed 13 December 2026)

- Suomi.fi, *Data permit for secondary use of social and health register data*.
- University of Eastern Finland library, *Act on the Secondary Use of Health and Social Data* (two pages).
- Vilpponen H. et al., *Secondary Use of Health Data: Centralized Structure and Information Security Frameworks in Finland*, arXiv:2412.06800.
- Findata, presentation to the Swedish eHealth Agency (*finland_findata.pdf*).
- Aalto University, *Secure operating environment for health and social data*.
- University of Helsinki, *Research Data Guide: Register Data*.
- Statistics Finland, *Rules and instructions of Research Services*.
