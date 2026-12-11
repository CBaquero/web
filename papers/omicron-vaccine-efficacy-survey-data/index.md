---
layout: paper
title: "Using Survey Data to Estimate the Impact of the Omicron Variant on Vaccine Efficacy against COVID-19 Infection"
description: "Scientific Reports (2023) paper by the CoronaSurveys team. Using millions of responses to the UMD Global COVID-19 Trends and Impact Survey (CTIS), it trains a Random Forest classifier on respondents with known test results to estimate who is infected from self-reported symptoms. The classifier outperforms fixed symptom rules (UMD, Stringent, Classic and Broad COVID-like illness). With self-reported vaccination status, it estimates vaccine efficacy against infection as 1 minus the ratio of prevalence among the vaccinated to prevalence among the unvaccinated. In South Africa, two-dose efficacy fell from 0.81 (August–September 2021, Delta) to 0.30 (December 2021, Omicron BA.1). Across other countries, efficacy fell from 0.53 to 0.45, and it was negatively correlated (about −0.6) with Omicron prevalence from GISAID. The study was done in January 2022, anticipating the Omicron wave."
authors: ["Jesús Rufino", "Carlos Baquero", "Davide Frey", "Christin A. Glorioso", "Antonio Ortega", "Nina Reščič", "Julian Charles Roberts", "Rosa E. Lillo", "Raquel Menezes", "Jaya Prakash Champati", "Antonio Fernández Anta"]
venue: "Scientific Reports"
venue_type: journal
volume: 13
firstpage: 900
year: 2023
pub_date: "2023/01/17"
publisher: "Nature Portfolio (Springer Nature)"
doi: "10.1038/s41598-023-27951-3"
pdf: /pdf/rufino2023-omicron-vaccine-efficacy-survey-scirep-published-ccby.pdf
pdf_version: "Published version (article 900), open access under CC BY 4.0. This copy already includes the publisher's correction of an author's name (Scientific Reports 13:1776, https://doi.org/10.1038/s41598-023-28948-8)."
keywords: ["COVID-19", "SARS-CoV-2", "Omicron", "vaccine efficacy", "vaccine effectiveness", "symptom surveys", "UMD Global CTIS", "random forest", "COVID-like illness", "prevalence estimation", "GISAID", "South Africa", "participatory surveillance", "CoronaSurveys"]
abstract: |
  Symptoms-based detection of SARS-CoV-2 infection is not a substitute for precise diagnostic tests but can provide insight into the likely level of infection in a given population. This study uses symptoms data collected in the Global COVID-19 Trends and Impact Surveys (UMD Global CTIS), and data on variants sequencing from GISAID. This work, conducted in January of 2022 during the emergence of the Omicron variant (subvariant BA.1), aims to improve the quality of infection detection from the available symptoms and to use the resulting estimates of infection levels to assess the changes in vaccine efficacy during a change of dominant variant; from the Delta dominant to the Omicron dominant period. Our approach produced a new symptoms-based classifier, Random Forest, that was compared to a ground-truth subset of cases with known diagnostic test status. This classifier was compared with other competing classifiers and shown to exhibit an increased performance with respect to the ground-truth data. Using the Random Forest classifier, and knowing the vaccination status of the subjects, we then proceeded to analyse the evolution of vaccine efficacy towards infection during different periods, geographies and dominant variants. In South Africa, where the first significant wave of Omicron occurred, a significant reduction of vaccine efficacy is observed from August-September 2021 to December 2021. For instance, the efficacy drops from 0.81 to 0.30 for those vaccinated with 2 doses (of Pfizer/BioNTech), and from 0.51 to 0.09 for those vaccinated with one dose (of Pfizer/BioNTech or Johnson & Johnson). We also extended the study to other countries in which Omicron has been detected, comparing the situation in October 2021 (before Omicron) with that of December 2021. While the reduction measured is smaller than in South Africa, we still found, for instance, an average drop in vaccine efficacy from 0.53 to 0.45 among those vaccinated with two doses. Moreover, we found a significant negative (Pearson) correlation of around −0.6 between the measured prevalence of Omicron in several countries and the vaccine efficacy in those same countries. This prediction, in January of 2022, of the decreased vaccine efficacy towards Omicron is in line with the subsequent increase of Omicron infections in the first half of 2022.
bibtex: |
  @article{Rufino23omicron,
    author    = {Jes{\'u}s Rufino and Carlos Baquero and Davide Frey and Christin A. Glorioso and Antonio Ortega and Nina Re{\v{s}}{\v{c}}i{\v{c}} and Julian Charles Roberts and Rosa E. Lillo and Raquel Menezes and Jaya Prakash Champati and Antonio Fern{\'a}ndez Anta},
    title     = {Using survey data to estimate the impact of the omicron variant on vaccine efficacy against {COVID-19} infection},
    journal   = {Scientific Reports},
    volume    = {13},
    pages     = {900},
    year      = {2023},
    doi       = {10.1038/s41598-023-27951-3}
  }
---

## Summary

In January 2022, as Omicron (BA.1) spread, this paper asked whether a large **daily symptom survey** could show quickly and cheaply how much protection vaccines still gave against infection, without clinical studies.

- **Data.** Responses to the **UMD Global COVID-19 Trends and Impact Survey** (CTIS, run with Facebook, over 100,000 responses a day worldwide outside the US), from June to December 2021. The responses include symptoms, testing and self-reported vaccination (none, one or two doses). Omicron's share of sequenced samples per country comes from **GISAID**.
- **A better symptom-based proxy.**
  - The **ground truth** is respondents who were tested in the last 14 days and know the result.
  - A **Random Forest** classifier trained on them labels everyone else as infected or not.
  - It was compared with four fixed COVID-like-illness rules (UMD, Stringent, Classic and Broad CLI) and tracked the confirmed-case data better.
- **Efficacy estimate.**
  - Prevalence for each vaccination level is the fraction of responses classified positive.
  - Vaccine efficacy against infection is estimated as **VE = 1 − P(vaccinated) / P(unvaccinated)**, with Katz-log confidence intervals.
  - Following the earlier survey study it builds on, the paper says "efficacy", noting that "effectiveness" may be the more accurate term.
- **South Africa** (and Gauteng province, where the first large Omicron wave hit). From August–September 2021 (Delta) to December 2021 (Omicron):
  - two-dose efficacy fell from **0.81 to 0.30** (Pfizer/BioNTech);
  - one-dose efficacy fell from **0.51 to 0.09** (Pfizer/BioNTech or Johnson & Johnson).
- **Other countries.** From October to December 2021, average two-dose efficacy fell from **0.53 to 0.45**. Across countries, efficacy had a significant **negative correlation of about −0.6** with Omicron prevalence.
- **Significance.** These January 2022 estimates anticipated the surge of Omicron infections in the first half of 2022, even in highly vaccinated countries, and agree with later clinical studies (e.g. Denmark and England).
  - Limitations: the survey cannot tell whether one dose means a single-dose vaccine or a first dose, or whether a respondent had a booster, and vaccination timing is not modelled.

## Cite this paper for

- **Estimating vaccine efficacy against infection from large-scale self-reported symptom surveys**, as a fast, cheap alternative to clinical studies when a new variant emerges.
- **A Random Forest symptom classifier trained on self-reported test results**, which outperforms fixed COVID-like-illness rules on UMD Global CTIS data.
- **Early (January 2022) evidence of reduced vaccine protection against Omicron BA.1 infection**, including in South Africa and its correlation with Omicron prevalence across countries.

## Implementations

- [GCGImdea/coronasurveys, papers/2022-omicron_efficacy_paper](https://github.com/GCGImdea/coronasurveys/tree/master/papers/2022-omicron_efficacy_paper) holds the aggregated data and the R scripts used in the paper, per its data availability statement. The CTIS microdata cannot be shared.

## Related papers (Carlos Baquero and co-authors)

- [Estimating the COVID-19 Prevalence in Spain With Indirect Reporting via Open Surveys]({{ '/papers/covid-prevalence-spain-indirect-reporting/' | relative_url }}). Frontiers in Public Health 2021, which validates CoronaSurveys' indirect reporting against Spain's serology study (R² = 0.89).
- [The CoronaSurveys System for COVID-19 Incidence Data Collection and Processing]({{ '/papers/coronasurveys-system/' | relative_url }}). Frontiers in Computer Science 2021, the CoronaSurveys project and its repository, which this paper builds on.
- [Consistent Comparison of Symptom-based Methods for COVID-19 Infection Detection]({{ '/papers/symptom-based-covid-detection-comparison/' | relative_url }}). International Journal of Medical Informatics 2023, a broader comparison of symptom-based detection methods on UMD-CTIS data.
- [Performance and Explainability of Feature Selection-Boosted Tree-Based Classifiers for COVID-19 Detection]({{ '/papers/feature-selection-tree-classifiers-covid-detection/' | relative_url }}). Heliyon 2024, tree-based classifiers with Shapley-guided feature selection on the same survey data.
- [Social Compliance With NPIs, Mobility Patterns, and Reproduction Number: Lessons From COVID-19 in Europe]({{ '/papers/social-compliance-npis-mobility-reproduction-number/' | relative_url }}). IEEE Access 2025, also using aggregated CTIS data.
