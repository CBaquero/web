---
layout: paper
title: "The CoronaSurveys System for COVID-19 Incidence Data Collection and Processing"
description: "System paper for CoronaSurveys, which estimated COVID-19 incidence worldwide from anonymous open surveys using indirect reporting (the network scale-up method): 'how many people do you know, and how many of them have had COVID-19 symptoms?'. It covers the web and mobile surveys in 60 languages, privacy-preserving daily aggregation into a public Git repository, outlier filtering, several estimation methods, and visualizations. Estimates for Spain's regions correlated with a national serology study (R² = 0.89)."
authors: ["Carlos Baquero", "Paolo Casari", "Antonio Fernández Anta", "Amanda García-García", "Davide Frey", "Augusto Garcia-Agundez", "Chryssis Georgiou", "Benjamin Girault", "Antonio Ortega", "Mathieu Goessens", "Harold A. Hernández-Roig", "Nicolas Nicolaou", "Efstathios Stavrakis", "Oluwasegun Ojo", "Julian C. Roberts", "Ignacio Sanchez"]
venue: "Frontiers in Computer Science"
venue_type: journal
volume: 3
year: 2021
pub_date: "2021/06/08"
publisher: "Frontiers Media"
doi: "10.3389/fcomp.2021.641237"
pdf: /pdf/baquero2021-coronasurveys-system-fcomp-published-ccby.pdf
pdf_version: "Published version (Front. Comput. Sci. 3:641237), open access under the Creative Commons Attribution License (CC BY 4.0)."
keywords: ["COVID-19", "epidemic monitoring", "open surveys", "indirect reporting", "network scale-up method", "crowdsourcing", "privacy", "data visualization", "mobile app", "CoronaSurveys"]
abstract: |
  CoronaSurveys is an ongoing interdisciplinary project developing a system to infer the incidence of COVID-19 around the world using anonymous open surveys. The surveys have been translated into 60 languages and are continuously collecting participant responses from any country in the world. The responses collected are pre-processed, organized, and stored in a version-controlled repository, which is publicly available to the scientific community. In addition, the CoronaSurveys team has devised several estimates computed on the basis of survey responses and other data, and makes them available on the project's website in the form of tables, as well as interactive plots and maps. In this paper, we describe the computational system developed for the CoronaSurveys project. The system includes multiple components and processes, including the web survey, the mobile apps, the cleaning and aggregation process of the survey responses, the process of storage and publication of the data, the processing of the data and the computation of estimates, and the visualization of the results. In this paper we describe the system architecture and the major challenges we faced in designing and deploying it.
bibtex: |
  @article{BaqueroCFGFGGGOGHNSORS21,
    author    = {Carlos Baquero and Paolo Casari and Antonio Fern{\'{a}}ndez Anta and Amanda Garc{\'{\i}}a{-}Garc{\'{\i}}a and Davide Frey and Augusto Garcia{-}Agundez and Chryssis Georgiou and Benjamin Girault and Antonio Ortega and Mathieu Goessens and Harold A. Hern{\'{a}}ndez{-}Roig and Nicolas Nicolaou and Efstathios Stavrakis and Oluwasegun Ojo and Julian C. Roberts and Ignacio Sanchez},
    title     = {The CoronaSurveys System for {COVID-19} Incidence Data Collection and Processing},
    journal   = {Frontiers in Computer Science},
    volume    = {3},
    pages     = {641237},
    year      = {2021},
    doi       = {10.3389/fcomp.2021.641237}
  }
---

## Summary

Early in the pandemic, officially confirmed cases undercounted infections because testing was scarce. **CoronaSurveys** ran from March 2020, starting in Spain, Portugal and Cyprus and later covering every country. It estimated incidence from **crowdsourced, anonymous open surveys** using **indirect reporting**, the **network scale-up method (NSUM)**. Instead of asking about themselves, participants report on their contacts. This widens coverage quickly, makes estimates converge faster, and protects privacy. The authors describe it as the largest NSUM deployment to date, and the only one collecting data continuously for over a year with open surveys.

- **Data collection.**
  - **Surveys:** web surveys and mobile apps in 60 languages, designed to be usable and accessible.
  - **Questions:** the core survey has two questions, "How many people do you know in this area (reach r)?" and "How many of them have had COVID-19 symptoms (cases c)?". The ratio c/r is a rough incidence estimate. Later questions track active cases, recent cases and fatalities.
- **Privacy and aggregation.**
  - **No personal data.** No personal questions are asked.
  - **Daily aggregation** into per-country CSV files in a **public, version-controlled repository** omits the time of day. It also tags responses from specific dissemination campaigns.
  - **Outlier filtering.** Heuristics discard, for example, an implausibly large reach, which also limits malicious or duplicated responses.
- **Estimation methods.** Estimates are computed daily and published in the repository:
  - NSUM estimates over batches of 300 responses, and weighted variants;
  - **cCFR-based** estimates that scale official fatalities by the ratio of a corrected case-fatality rate to a reference rate;
  - estimates from the University of Maryland symptom survey, both from direct symptom questions and with NSUM applied to its indirect question.
- **Visualization.** Interactive global maps, per-country comparisons with official data, local and regional plots, and participation statistics.
- **Validation.** Estimates were compared with Spain's national serology study across its autonomous communities. CoronaSurveys reached n = 67,199 people through indirect reports, against 61,075 serology participants, and the two correlated with **R² = 0.89**.
- **Limitations.** Response volume is the main constraint, and outlier detection is heuristic and could be made more resilient to malicious responses.

## Cite this paper for

- **The CoronaSurveys system**: architecture, data pipeline and estimation methods for monitoring COVID-19 with anonymous open surveys.
- **Indirect reporting (the network scale-up method) at global scale** for epidemic monitoring, with privacy-preserving collection and publication of the data.
- **Agreement between open-survey estimates and serology**: R² = 0.89 against Spain's regional serology study.

## Implementations

- [GCGImdea/coronasurveys](https://github.com/GCGImdea/coronasurveys) is the project's public repository, described in the paper. It holds the aggregated survey data, the estimation code, the app, and plots and reports.

## Related papers (Carlos Baquero and co-authors)

- [CoronaSurveys: Using Surveys with Indirect Reporting to Estimate the Incidence and Evolution of Epidemics]({{ '/papers/coronasurveys-indirect-reporting-epidemics/' | relative_url }}). KDD 2020 Humanitarian Mapping workshop (arXiv), on the network scale-up method for epidemic monitoring in low- and middle-income countries.
- [Measuring Icebergs: Using Different Methods to Estimate the Number of COVID-19 Cases in Portugal and Spain]({{ '/papers/measuring-icebergs-covid-portugal-spain/' | relative_url }}). medRxiv 2020, the first CoronaSurveys report, comparing survey-based and fatality-based case estimates.
- [Estimating the COVID-19 Prevalence in Spain With Indirect Reporting via Open Surveys]({{ '/papers/covid-prevalence-spain-indirect-reporting/' | relative_url }}). Frontiers in Public Health 2021, which validates CoronaSurveys' indirect reporting against Spain's serology study (R² = 0.89).
- [Using Survey Data to Estimate the Impact of the Omicron Variant on Vaccine Efficacy against COVID-19 Infection]({{ '/papers/omicron-vaccine-efficacy-survey-data/' | relative_url }}). Scientific Reports 2023, which uses a Random Forest symptom classifier on UMD-CTIS data to estimate the drop in vaccine efficacy under Omicron.
- [Performance and Explainability of Feature Selection-Boosted Tree-Based Classifiers for COVID-19 Detection]({{ '/papers/feature-selection-tree-classifiers-covid-detection/' | relative_url }}). Heliyon 2024, the follow-up: tree-based classifiers with Shapley-guided feature selection on UMD-CTIS data.
- [Consistent Comparison of Symptom-based Methods for COVID-19 Infection Detection]({{ '/papers/symptom-based-covid-detection-comparison/' | relative_url }}). International Journal of Medical Informatics 2023, which compares 15 symptom-based detection methods on UMD-CTIS data.
- [Social Compliance With NPIs, Mobility Patterns, and Reproduction Number: Lessons From COVID-19 in Europe]({{ '/papers/social-compliance-npis-mobility-reproduction-number/' | relative_url }}). IEEE Access 2025, also with Antonio Fernández Anta, on how NPIs, mobility and Rt relate across 13 European countries, using aggregated CTIS data from the CoronaSurveys repository.
- [Bounding Byzantine Impact in Open CRDT Systems]({{ '/papers/bounding-byzantine-impact-open-crdt-systems/' | relative_url }}). PaPoC 2026, a later paper with Antonio Fernández Anta and Davide Frey, on a different topic (CRDT security).
