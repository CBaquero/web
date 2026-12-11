---
layout: paper
title: "CoronaSurveys: Using Surveys with Indirect Reporting to Estimate the Incidence and Evolution of Epidemics"
description: "Paper presented at the KDD 2020 Workshop on Humanitarian Mapping (arXiv 2020) proposing open, anonymous surveys with indirect reporting (the network scale-up method) to estimate epidemic incidence cheaply, especially in low- and middle-income countries with limited testing. Participants report how many people they know in an area and how many of those had COVID-19 symptoms, which preserves privacy and reaches a larger share of the population than individual surveys. Estimates are compared with a delay-corrected case fatality ratio (cCFR) and, for Spain, with the national IgG serology study. In Spain (13–27 April 2020), survey and cCFR estimates averaged 6.2% and 6.56% against a 6.33% serology prevalence, with error falling as regional reach grows. In Brazil, survey and cCFR estimates agree (about 1% of the population); in Ecuador and Ukraine, surveys exceed cCFR estimates several-fold, which remains unexplained."
authors: ["Oluwasegun Ojo", "Augusto García-Agundez", "Benjamin Girault", "Harold Hernández", "Elisa Cabana", "Amanda García-García", "Payman Arabshahi", "Carlos Baquero", "Paolo Casari", "Ednaldo José Ferreira", "Davide Frey", "Chryssis Georgiou", "Mathieu Goessens", "Anna Ishchenko", "Ernesto Jiménez", "Oleksiy Kebkal", "Rosa Lillo", "Raquel Menezes", "Nicolas Nicolaou", "Antonio Ortega", "Paul Patras", "Julian C. Roberts", "Efstathios Stavrakis", "Yuichi Tanaka", "Antonio Fernández Anta"]
venue: "arXiv:2005.12783 [cs.DC]; presented at the KDD 2020 Workshop on Humanitarian Mapping"
venue_type: preprint
year: 2020
pub_date: "2020/05/24"
publisher: "arXiv"
report_number: "arXiv:2005.12783"
arxiv_id: "2005.12783"
doi: "10.48550/arXiv.2005.12783"
pdf: /pdf/ojo2020-coronasurveys-indirect-reporting-arxiv-ccby.pdf
pdf_version: "Authors' version (arXiv v2, 26 June 2020), licensed CC BY 4.0. Presented at the KDD Workshop on Humanitarian Mapping, San Diego, 24 August 2020."
other_versions:
  - label: "arXiv abstract page: arXiv:2005.12783"
    url: "https://arxiv.org/abs/2005.12783"
  - label: "HAL hal-03145879"
    url: "https://inria.hal.science/hal-03145879"
keywords: ["COVID-19", "epidemics", "open surveys", "indirect reporting", "network scale-up method", "crowdsourcing", "privacy", "case fatality ratio", "serology", "low- and middle-income countries", "LMICs", "Brazil", "Ecuador", "Ukraine", "Spain", "CoronaSurveys"]
abstract: |
  The world is suffering from a pandemic called COVID-19, caused by the SARS-CoV-2 virus. National governments have problems evaluating the reach of the epidemic, due to having limited resources and tests at their disposal. This problem is especially acute in low and middle-income countries (LMICs). Hence, any simple, cheap and flexible means of evaluating the incidence and evolution of the epidemic in a given country with a reasonable level of accuracy is useful. In this paper, we propose a technique based on (anonymous) surveys in which participants report on the health status of their contacts. This indirect reporting technique, known in the literature as network scale-up method, preserves the privacy of the participants and their contacts, and collects information from a larger fraction of the population (as compared to individual surveys). This technique has been deployed in the CoronaSurveys project, which has been collecting reports for the COVID-19 pandemic for more than two months. Results obtained by CoronaSurveys show the power and flexibility of the approach, suggesting that it could be an inexpensive and powerful tool for LMICs.
bibtex: |
  @misc{Ojo20coronasurveys,
    author        = {Oluwasegun Ojo and Augusto Garc{\'i}a-Agundez and Benjamin Girault and Harold Hern{\'a}ndez and Elisa Cabana and Amanda Garc{\'i}a-Garc{\'i}a and Payman Arabshahi and Carlos Baquero and Paolo Casari and Ednaldo Jos{\'e} Ferreira and Davide Frey and Chryssis Georgiou and Mathieu Goessens and Anna Ishchenko and Ernesto Jim{\'e}nez and Oleksiy Kebkal and Rosa Lillo and Raquel Menezes and Nicolas Nicolaou and Antonio Ortega and Paul Patras and Julian C. Roberts and Efstathios Stavrakis and Yuichi Tanaka and Antonio Fern{\'a}ndez Anta},
    title         = {{CoronaSurveys}: Using Surveys with Indirect Reporting to Estimate the Incidence and Evolution of Epidemics},
    year          = {2020},
    eprint        = {2005.12783},
    archivePrefix = {arXiv},
    primaryClass  = {cs.DC},
    note          = {Presented at the KDD Workshop on Humanitarian Mapping, San Diego, August 2020},
    doi           = {10.48550/arXiv.2005.12783}
  }
---

## Summary

Early in an epidemic, testing is scarce, and confirmed counts badly understate incidence, especially in **low- and middle-income countries (LMICs)**. This paper proposes a cheap, flexible, privacy-preserving alternative and reports two months of experience with it in the **CoronaSurveys** project.

- **Indirect reporting (network scale-up method).**
  - Participants choose an area and answer two questions: how many people they know there, and how many of those had COVID-19 symptoms or a diagnosis.
  - Reporting on contacts rather than oneself **protects privacy**, avoiding de-anonymization risk if raw data leak. It also **covers far more people** per response than individual surveys.
  - Responses are aggregated after outlier filtering, and the data are published openly on GitHub.
- **Independent reference: delay-corrected CFR.**
  - A **corrected case fatality ratio** (cCFR) accounts for the delay from confirmation to death (log-normal, mean 13 days), and compares it with a baseline to infer the share of cases detected.
  - From May 2020, Spain's national **serology study** provides a direct benchmark.
- **Spain (13–27 April 2020).**
  - Official RT-PCR counts were about an order of magnitude below the IgG prevalence of **6.33%**.
  - The **survey estimate averaged 6.2%** and the **cCFR estimate 6.56%**, both close to serology (relative differences of about 2% and 4%).
  - By region, **error decreases as survey reach increases**.
- **LMICs.**
  - **Brazil** (17 May, 41 responses): survey and cCFR estimates agree at about **1% of the population**, roughly ten times the confirmed cases.
  - **Ecuador and Ukraine** (30 responses each): estimates are an order of magnitude above confirmed counts, but the **surveys exceed the cCFR estimates several-fold**. This is not explained by geographic bias. The authors suspect different reporting criteria make the cCFR unreliable there.
- **Conclusion.** Indirect-reporting surveys can be an inexpensive and powerful epidemic-monitoring tool for LMICs.

## Cite this paper for

- **Indirect-reporting (network scale-up) open surveys for epidemic surveillance**: privacy-preserving, cheap and quick to deploy.
- **Early validation against serology**: CoronaSurveys and delay-corrected CFR estimates in Spain closely matched the national IgG prevalence (April 2020).
- **Applying open surveys in low- and middle-income countries** (Brazil, Ecuador, Ukraine) where testing is limited.

## Implementations

- [GCGImdea/coronasurveys](https://github.com/GCGImdea/coronasurveys) holds the survey data and estimation code, as stated in the paper.

## Related papers (Carlos Baquero and co-authors)

- [Measuring Icebergs: Using Different Methods to Estimate the Number of COVID-19 Cases in Portugal and Spain]({{ '/papers/measuring-icebergs-covid-portugal-spain/' | relative_url }}). medRxiv 2020, the first CoronaSurveys report.
- [Estimating the COVID-19 Prevalence in Spain With Indirect Reporting via Open Surveys]({{ '/papers/covid-prevalence-spain-indirect-reporting/' | relative_url }}). Frontiers in Public Health 2021, a fuller validation against Spain's serology study (R² = 0.89 across regions).
- [The CoronaSurveys System for COVID-19 Incidence Data Collection and Processing]({{ '/papers/coronasurveys-system/' | relative_url }}). Frontiers in Computer Science 2021, the system paper.
